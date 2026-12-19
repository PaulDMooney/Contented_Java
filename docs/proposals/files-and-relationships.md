# Files and relationships

How the system stores **files**, and how content items record what they **reference**, both
files and other content items. This builds on the content model in
[content-model-redesign.md](content-model-redesign.md): content items, their language variants,
and each variant's versions.

Two words carry this design:

- A **File** is the core's record of one stored binary: its name, size, hash, media type, and
  where its bytes are. It is a core concept, separate from any content type. A content type
  someone calls "File" or "Document" is content that *references* a File. It is not a File.
- A **reference** is a content version pointing at a File or at another content item. References
  are written inside the content item version's `data` and also recorded in flat relationship
  tables, so usage and orphans can be found with a query.

The short version:

- **Files** are rows in a `file` table. The bytes live in a pluggable **storage backend**, named
  by a configured id, whose type decides the shape of the location data and which handler reads
  and writes the bytes ([§1](#1-files)).
- **Derived files**, such as image renditions or a text extract, are Files that content can
  reference directly, like any other. A pointer to the File they were made from is kept as
  extra information ([§1](#derived-files)).
- **Uploads** go to a staging area first. The response reports any existing Files with the same
  hash, and the client decides whether to create a new File or use the existing one
  ([§2](#2-uploading)).
- **References** live in content item `data`. On every save they are extracted into one
  relationship table per target kind, with real foreign keys ([§3](#3-relationships)).
- **Examples** of a Document and a Header Banner are in [§4](#4-examples).

## 1. Files

### The `file` table

```sql
CREATE TABLE file (
  file_id            uuid        PRIMARY KEY,          -- UUIDv7, server-generated
  original_filename  text        NOT NULL,             -- the name the bytes arrived with
  size_bytes         bigint      NOT NULL,
  hash               text        NOT NULL,             -- algorithm-prefixed: 'sha256:9f86d0…'
  media_type         text        NOT NULL,             -- detected by the server, not declared
  storage_backend    text        NOT NULL,             -- a configured backend id: 's3-primary'
  storage_data       jsonb       NOT NULL,             -- backend-relative locator, shaped by the backend's type
  attributes         jsonb,                            -- what the bytes are: width/height, pages, duration…
  derived_from       uuid        REFERENCES file ON DELETE SET NULL,  -- lineage, informational
  derivation         jsonb,                            -- how it was derived; kept if the source goes
  created_datetime   timestamptz NOT NULL
);

CREATE INDEX ON file (hash);           -- duplicate detection; deliberately not unique
CREATE INDEX ON file (derived_from);   -- "the renditions of this file"
```

Notes on the fields:

- **`original_filename`** is a fact about the upload. A display title, alt text, or any name in a
  particular language belongs on the content that references the File.
- **`hash`** carries its algorithm in the value, so the algorithm can change later without
  guessing what old rows used. It is indexed but **not unique**: duplicates are allowed when the
  user asks for one ([§2](#2-uploading)).
- **`media_type`** is detected from the bytes (for example with Tika). A type the client declares
  is not trusted.
- **`storage_data`** says *where the bytes are*. **`attributes`** says *what the bytes are*. They
  are kept apart so that anything picking a rendition by width never needs to know about S3.
- Every row is a real, available File. There is no pending status: uploads in progress live in
  their own table until they complete ([§2](#2-uploading)).

### Storage backends

A File names a **configured backend**, not a storage type:

```yaml
contented:
  storage:
    backends:
      s3-primary:
        type: s3
        bucket: contented-files
        prefix: files/
        staging-prefix: staging/
      local-archive:
        type: filesystem
        root: /var/lib/contented/files
        staging-root: /var/lib/contented/staging
```

- The backend's **type** selects a `StorageHandler` bean, found by type the same way content-type
  hooks are found, with no registration step. The handler owns the shape of `storage_data`: it
  validates it, resolves it to bytes, and stages, moves and deletes them.
- **`storage_data` is relative to the backend**, for example `{"key": "9f/86/9f86d0…"}`, never
  an absolute URL. A new bucket, credentials or CDN host is a configuration change, not a data
  migration.
- **Backend ids are permanent.** A backend's settings can change, but its id can't be renamed or
  removed while any File uses it.

### Files don't change

The normal API never changes a File's bytes. Replacing a document's PDF means creating a new
File, and the content's next version references it. Live and archived versions therefore keep
pointing at exactly the bytes they were published with, and a CDN copy of a File can be cached
forever.

An emergency overwrite, for cases such as a legal takedown or a leaked secret, is an open
question ([§6](#6-open-questions)).

### Derived files

Bytes generated from another File, such as image renditions or a text extract of a PDF, are
ordinary Files. **Content can reference them directly**, exactly as it references an original:
a banner's `data` names the renditions it uses, a document's `data` names its text extract. A
derived File has its own references, its own usage, and its own protection from deletion.

**Lineage is extra information on top of that.** Two columns record where a derived File came
from:

- **`derived_from`** points at the source File.
- **`derivation`** records how the File was made:

```json
{"kind": "rendition", "width": 1920, "format": "webp"}
{"kind": "text-extract", "tool": "tika", "toolVersion": "3.1"}
```

Hooks and handlers can use it however they need. It answers questions like these:

- What has been generated from this File, for the UI to list, or to regenerate when the
  rendition settings change?
- Which text extracts came from an old Tika version, and need redoing?
- What was this rendition made from, for an editor looking at it?

Since lineage is informational, deleting a source doesn't delete its derivatives: `derived_from`
becomes null and `derivation` stays as a record of how the File was made. A derivative that
content still references keeps working. One that nothing references is an ordinary orphan.

### Files have no language

A File is bytes, and bytes have no language. A French PDF is a different File, referenced by the
French variant of the content. Translated alt text lives on the referring content's variant.

## 2. Uploading

An upload goes to a staging area first, so the user can be told about duplicates before a File
exists:

```mermaid
sequenceDiagram
    participant UI
    participant API
    participant Storage as Storage backend

    UI->>API: POST /uploads (stream the bytes)
    API->>Storage: stream into staging, hashing on the way
    API-->>UI: uploadId, hash, size, mediaType, matches[]
    alt create a new File
        UI->>API: POST /uploads/{uploadId}/complete {"action": "create"}
        API->>Storage: move staging → final location
        API-->>UI: 201 + Location: /files/{fileId}
    else use an existing File
        UI->>API: POST /uploads/{uploadId}/complete {"action": "useExisting", "fileId": …}
        API->>Storage: delete the staged bytes
        API-->>UI: 200, the existing File
    end
```

- **The server computes the hash, and only the server.** It hashes the bytes while streaming
  them into staging, so the check costs no extra read, and the duplicate check comes back in the
  upload response. A hash a client computed is never asked for or trusted.
- **Staging lives in the destination backend**, so completing is a move within one system:
  - on a filesystem, a rename on the same volume, which is instant;
  - on S3, a copy within S3 then a delete, so the bytes never pass back through the application.
    Objects over 5 GB need a multipart copy.

  The upload names its destination backend, or gets the configured default.
- **Duplicates are advisory.** Two people uploading the same bytes at the same moment can both
  see no match and both create a File. That is allowed, because duplicates are allowed.

### Upload sessions and cleanup

```sql
CREATE TABLE file_upload (
  upload_id          uuid        PRIMARY KEY,
  storage_backend    text        NOT NULL,
  staging_data       jsonb       NOT NULL,
  original_filename  text        NOT NULL,
  size_bytes         bigint      NOT NULL,
  hash               text        NOT NULL,
  media_type         text        NOT NULL,
  created_datetime   timestamptz NOT NULL,
  expires_datetime   timestamptz NOT NULL
);
```

A scheduled sweep deletes expired uploads and their staged bytes. On S3, a lifecycle rule on the
staging prefix is a backstop that needs no code.

## 3. Relationships

### Content item `data` is the system of record

References are written inside a content item version's `data`, where they belong to the
content. On every save they are also extracted into flat relationship tables, the same way
Elasticsearch documents are derived from Postgres. The tables are an index of content item
`data`, rebuilt on each save and rebuildable for everything, and they make two questions cheap:

- **Usage:** what references this File or content item, and is the referrer live, working or
  archived?
- **Orphans:** which Files does nothing reference?

### Finding references

Finding the references in content item `data` is the job of each content type's hooks. The core
supplies a default hook that uses a convention, a `$ref` object anywhere in a version's `data`:

```json
{"$ref": {"file": "0193f5a2-…"}}
{"$ref": {"content": "0193f5b7-…"}}
```

A content type that uses the convention needs no code of its own. One with a different shape
supplies its own hook.

### One table per target kind

```sql
CREATE TABLE content_variant_version_file_ref (
  version_id  uuid NOT NULL REFERENCES content_variant_version ON DELETE CASCADE,
  file_id     uuid NOT NULL REFERENCES file                    ON DELETE CASCADE,
  metadata    jsonb,                         -- owned by the hook; the default: {"paths": ["$.file"]}
  PRIMARY KEY (version_id, file_id)
);
CREATE INDEX ON content_variant_version_file_ref (file_id);

CREATE TABLE content_variant_version_content_ref (
  version_id         uuid NOT NULL REFERENCES content_variant_version ON DELETE CASCADE,
  target_identifier  uuid NOT NULL REFERENCES content_item            ON DELETE CASCADE,
  metadata           jsonb,
  PRIMARY KEY (version_id, target_identifier)
);
CREATE INDEX ON content_variant_version_content_ref (target_identifier);
```

```mermaid
erDiagram
    CONTENT_VARIANT_VERSION ||--o{ CONTENT_VARIANT_VERSION_FILE_REF : "references"
    FILE ||--o{ CONTENT_VARIANT_VERSION_FILE_REF : "referenced by"
    CONTENT_VARIANT_VERSION ||--o{ CONTENT_VARIANT_VERSION_CONTENT_REF : "references"
    CONTENT_ITEM ||--o{ CONTENT_VARIANT_VERSION_CONTENT_REF : "referenced by"
    FILE |o--o{ FILE : "derived from"
```

- **Each table is a set.** A version that references the same target in several places has one
  row for it. Where the references sit is the hook's business, kept in `metadata`; the default
  hook records the list of JSON paths.
- **Real foreign keys.** One table per target kind means the database itself rejects a reference
  to something that doesn't exist, and deletes cascade.
- **References are per version.** Versions don't change once they are live or archived, so
  neither do their references. Only the working draft's rows are rewritten, on each save.
- **A content reference names the `identifier`.** It is language-agnostic and version-agnostic.
  Which variant and which version to follow is decided when the reference is resolved, the same
  way delivery picks a language.
- **Derived Files are referenced like any other File.**

### Deleting a referenced target

Deleting a File or content item that a **live or working** version references is a `409`. The
problem body lists the references, and the client can repeat the delete with `?force=true`.
References from **archived** versions don't protect a target: deleting it cascades to their
relationship rows.

The client can ask for the references before deleting, for example to show the user what would
break:

```
GET /files/{fileId}/references
GET /contentitems/{identifier}/references
```

```json
[
  {"identifier": "0193f5b7-…", "language": "en", "versionId": "0193f5c1-…", "state": "LIVE"},
  {"identifier": "0193f5b7-…", "language": "fr", "versionId": "0193f5c4-…", "state": "WORKING"},
  {"identifier": "0193f5b7-…", "language": "en", "versionId": "0193f5bf-…", "state": "ARCHIVED"}
]
```

`state` is worked out from the variant's pointers, as everywhere else.

### Broken references are rejected on save

A save whose `data` references a File or content item that doesn't exist is a `400`, listing the
broken paths and targets. Nothing is written. This keeps content item `data` and the
relationship tables in agreement: a reference the tables don't know about can't be saved.

This is the case where restoring an old version meets a deleted target. Restore is a client
workflow ([api-proposal.md §2](api-proposal.md#2-endpoints)): the client reads the old version,
writes its `data` back as the working draft, and if the write is rejected, the user fixes the
broken references in the editor before saving again.

### Usage and orphan queries

What current content references a File:

```sql
SELECT cv.identifier, cv.language,
       CASE WHEN r.version_id = cv.live_version_id THEN 'LIVE' ELSE 'WORKING' END AS state
FROM content_variant_version_file_ref r
JOIN content_variant cv
  ON r.version_id IN (cv.live_version_id, cv.working_version_id)
WHERE r.file_id = :fileId;
```

Files that no version references:

```sql
SELECT f.*
FROM file f
WHERE NOT EXISTS (SELECT 1 FROM content_variant_version_file_ref r
                  WHERE r.file_id = f.file_id);
```

Joining to the pointers instead, as in the first query, finds Files referenced only by history.

## 4. Examples

Ids are shortened. Content types are illustrative: the core knows nothing about "document" or
"header-banner"; it only sees `$ref` objects in content item `data`.

### Document

A downloadable report, in English and French. Each language has its own PDF, and each PDF has a
text extract for search.

**Files:**

| `file_id` | `original_filename` | `media_type` | `derived_from` | `derivation` | `attributes` |
|---|---|---|---|---|---|
| `F1` | `annual-report-2025.pdf` | `application/pdf` | | | `{"pages": 48}` |
| `F1x` | `annual-report-2025.txt` | `text/plain` | `F1` | `{"kind": "text-extract", "tool": "tika", "toolVersion": "3.1"}` | |
| `F2` | `rapport-annuel-2025.pdf` | `application/pdf` | | | `{"pages": 52}` |
| `F2x` | `rapport-annuel-2025.txt` | `text/plain` | `F2` | `{"kind": "text-extract", "tool": "tika", "toolVersion": "3.1"}` | |

All four have `storage_backend` `s3-primary` and `storage_data` like `{"key": "9f/86/9f86d0…"}`.

**Content item** `D1`, `contentType` `document`, two variants:

```json
// en variant, version V1
{
  "title": "Annual report 2025",
  "summary": "Our results for the year.",
  "file": {"$ref": {"file": "F1"}},
  "textExtract": {"$ref": {"file": "F1x"}}
}

// fr variant, version V2
{
  "title": "Rapport annuel 2025",
  "summary": "Nos résultats de l'année.",
  "file": {"$ref": {"file": "F2"}},
  "textExtract": {"$ref": {"file": "F2x"}}
}
```

**Relationship rows:**

| `version_id` | `file_id` | `metadata` |
|---|---|---|
| `V1` | `F1` | `{"paths": ["$.file"]}` |
| `V1` | `F1x` | `{"paths": ["$.textExtract"]}` |
| `V2` | `F2` | `{"paths": ["$.file"]}` |
| `V2` | `F2x` | `{"paths": ["$.textExtract"]}` |

**Indexing.** The Document's indexing hook receives the version, follows `textExtract` to `F1x`,
and reads the text through the storage handler into the search document's body. The extracted
text never sits in content item `data` or in a database row. If the extract were instead made
asynchronously after the save, the hook would find it through `F1`'s lineage rather than a
reference ([§6](#6-open-questions)).

**Lineage at work.** When Tika is upgraded, a query on `derivation` finds every extract made by
the old version, and `derived_from` says which PDF to re-extract each one from.

**Replacing the PDF.** The editor uploads a corrected PDF, which becomes a new File `F3` with a
new extract `F3x`, and saves the English draft referencing both. Publishing makes that live. The
archived `V1` still references `F1` and `F1x`, so history shows exactly what was published and
what it was searchable by.

**Where it's served from.** A Document will likely also need to say where its File is published,
such as a CDN URL. That's produced by publishing, not authored, and is an open question
([§6](#6-open-questions)).

### Header Banner

A banner with a headline in English and French over one background image, linking to a landing
page. The image was generated at several sizes.

**Files:**

| `file_id` | `original_filename` | `media_type` | `derived_from` | `derivation` | `attributes` |
|---|---|---|---|---|---|
| `F5` | `summer-beach.jpg` | `image/jpeg` | | | `{"width": 6000, "height": 2000}` |
| `F5a` | `summer-beach-1920.webp` | `image/webp` | `F5` | `{"kind": "rendition", "width": 1920, "format": "webp"}` | `{"width": 1920, "height": 640}` |
| `F5b` | `summer-beach-768.webp` | `image/webp` | `F5` | `{"kind": "rendition", "width": 768, "format": "webp"}` | `{"width": 768, "height": 256}` |

**Content item** `B1`, `contentType` `header-banner`, two variants that share the image and its
renditions:

```json
// en variant, version V7
{
  "headline": "Summer sale",
  "altText": "A beach at sunset",
  "background": {
    "original": {"$ref": {"file": "F5"}},
    "renditions": [
      {"$ref": {"file": "F5a"}},
      {"$ref": {"file": "F5b"}}
    ]
  },
  "link": {"$ref": {"content": "P1"}}
}

// fr variant, version V8: the same, with "Soldes d'été" and French alt text
```

**Relationship rows** for `V7`; `V8` has the same:

| table | `version_id` | target | `metadata` |
|---|---|---|---|
| file | `V7` | `F5` | `{"paths": ["$.background.original"]}` |
| file | `V7` | `F5a` | `{"paths": ["$.background.renditions[0]"]}` |
| file | `V7` | `F5b` | `{"paths": ["$.background.renditions[1]"]}` |
| content | `V7` | `P1` | `{"paths": ["$.link"]}` |

**Rendering.** Whatever renders the banner reads the renditions straight from `data` and picks
one by each File's `attributes.width`. Which renditions a banner uses is an editorial choice
recorded in its version, so a hand-picked crop for small screens is just another entry in the
list.

**Lineage at work.** The UI can show that `F5a` and `F5b` were generated from `F5`. If the
rendition settings change, `GET /files/F5/derivatives` lists what to regenerate, and the editor
saves a new draft referencing the new renditions.

**Deleting the original.** `DELETE /files/F5` is a `409`, because both live banner variants
reference it. `GET /files/F5/references` shows the UI which content would break. With
`?force=true`, `F5` and its two reference rows go. The renditions stay: their `derived_from`
becomes null, they're still referenced, and the live banners still render. The live banners'
`background.original` now resolves to nothing, and the next save of either banner is rejected
until the editor removes or replaces it.

## 5. API

These sit beside `/contentitems`, since a File is not a content item.

| Method & path | Request body | Success | Notes |
|---|---|---|---|
| `POST /uploads` | the bytes, with the filename; optional `backend` | `201` | `{ uploadId, hash, sizeBytes, mediaType, matches: [File…] }`. Stages the bytes; creates no File |
| `POST /uploads/{uploadId}/complete` | `{"action": "create"}` or `{"action": "useExisting", "fileId": …}` | `201` + `Location: /files/{fileId}`, or `200` | `404` if the upload is unknown or expired |
| `GET /files/{fileId}` | — | `200` | the File's metadata |
| `GET /files/{fileId}/content` | — | `200` or `302` | the bytes, streamed or redirected to the backend (for example a presigned URL), as the backend's handler decides |
| `GET /files/{fileId}/derivatives` | — | `200` | Files derived from this one |
| `GET /files/{fileId}/references` | — | `200` | referencing versions with their state |
| `DELETE /files/{fileId}` | — | `204` | `409` if live or working content references it; `?force=true` deletes anyway |
| `GET /contentitems/{identifier}/references` | — | `200` | referencing versions with their state |

Deleting a content item follows the same `409` and `?force=true` rule as deleting a File.

## 6. Open questions

- **Emergency overwrite.** A break-glass operation that replaces a File's bytes in place. It
  would recompute hash, size, media type and attributes; regenerate or delete derivatives and
  re-index what used them; purge CDN copies; and leave an audit record. It silently changes every
  version that references the File, archived ones included, which is why it's an emergency tool
  and not part of the normal API.
- **What happens during publication.** Publishing may need to do more than move a pointer, for
  example upload a Document's PDF to a CDN. That raises where the CDN URL is stored, and how a
  publish knows a File is already there. Ideas so far, sketched in
  [WIP_publishing.md](WIP_publishing.md):
  - Publication data lives in its own tables, beside the version, not in content item `data` or
    on the `file` row. Several content items can publish the same File to different places.
  - Configured **publish targets**, like storage backends, whose type selects a handler.
  - A `file_publication` row per object at a target, holding the handler's data (such as the
    public URL), and a join table linking it to the versions that use it. Current publications
    are those linked to a live version; history is all of them.
  - A content type's publish hook checks for an existing row before uploading, and links to it
    instead of uploading again.
  - Uploading before the pointers move, so a failed upload fails the publish, rather than after
    commit. Either way, publish gains phases ([todo.md §3](todo.md#3-hooks-and-ordering)).
- **Generating derivatives.** What creates renditions and text extracts, and when. It will
  probably differ by content type. Two shapes seem likely:
  - **Asynchronously, after the save.** A handler creates the derivative later, for example a
    text extractor. The content doesn't reference it; handlers that need it, such as the indexer,
    find it by following the lineage from the File the content does reference. A derivative made
    after the content was indexed still means re-indexing that content, which depends on the
    events in [todo.md §3](todo.md#3-hooks-and-ordering).
  - **Before the save, driven by the client.** After a successful upload, the UI asks for the
    derivatives it wants, for example through an API that names a derivation handler such as
    `textextractor` or `renditionmaker`, or creates them some other way. By the time the content
    is saved, the derivatives exist and the content references them directly.
- **Uploading straight to storage.** Whether large uploads can go straight to staging with a
  presigned URL instead of through the application. The server no longer sees the bytes as they
  arrive, so it would have to read them back from staging to hash them, or use a checksum the
  backend computes itself. A hash the client supplies is still not trusted.
- **Access control.** Whether some Files are private, and how `GET /files/{fileId}/content`
  decides who may read them.
