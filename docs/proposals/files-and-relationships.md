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
  are written inside the version's `data` and also recorded in flat relationship tables, so
  usage and orphans can be found with a query.

The short version:

- **Files** are rows in a `file` table. The bytes live in a pluggable **storage backend**, named
  by a configured id, whose type decides the shape of the location data and which handler reads
  and writes the bytes ([§1](#1-files)).
- **Derived files**, such as image renditions or a text extract, are Files with a pointer to the
  File they were made from ([§1](#derived-files)).
- **Uploads** go to a staging area first. The response reports any existing Files with the same
  hash, and the client decides whether to create a new File or use the existing one
  ([§2](#2-uploading)).
- **References** live in `data`. On every save they are extracted into one relationship table per
  target kind, with real foreign keys ([§3](#3-relationships)).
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
  derived_from       uuid        REFERENCES file ON DELETE CASCADE,
  derivation         jsonb,                            -- how it was derived; set iff derived_from is
  created_datetime   timestamptz NOT NULL,
  CHECK ((derived_from IS NULL) = (derivation IS NULL))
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
ordinary Files with lineage:

- **`derived_from`** points at the source File. Derivatives are deleted with their source.
- **`derivation`** records how the File was made, so it can be regenerated, and so stale
  derivatives can be found with a query:

```json
{"kind": "rendition", "width": 1920, "format": "webp"}
{"kind": "text-extract", "tool": "tika", "toolVersion": "3.1"}
```

Content normally references the **original**, and finds derivatives through lineage. Derivatives
are regenerable, so content shouldn't pin them. Content can still reference a derivative directly
when an editor hand-picks one ([§4](#header-banner)).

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

    opt skip uploading a known duplicate
        UI->>UI: hash the file locally (SHA-256)
        UI->>API: GET /files?hash=sha256:…
        API-->>UI: matching Files, if any
    end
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

- **The duplicate check is part of the upload response.** The server hashes the bytes while
  streaming them into staging, so the check costs no extra read.
- **The optional first step** lets the UI skip uploading at all when the user picks an existing
  File. The server never trusts that hash: a real upload is always hashed by the server.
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

### `data` is the system of record

References are written inside a version's `data`, where they belong to the content. On every
save they are also extracted into flat relationship tables, the same way Elasticsearch documents
are derived from Postgres. The tables are an index of `data`, rebuilt on each save and
rebuildable for everything, and they make two questions cheap:

- **Usage:** what references this File or content item, and is the referrer live, working or
  archived?
- **Orphans:** which Files does nothing reference?

### Finding references

Finding the references in `data` is the job of each content type's hooks. The core supplies a
default hook that uses a convention, a `$ref` object anywhere in `data`:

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
- **Derived Files aren't referenced through these tables.** Their link to the source is
  `derived_from`.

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
broken paths and targets. Nothing is written. This keeps `data` and the relationship tables in
agreement: a reference the tables don't know about can't be saved.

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

Original Files that no version references:

```sql
SELECT f.*
FROM file f
WHERE f.derived_from IS NULL
  AND NOT EXISTS (SELECT 1 FROM content_variant_version_file_ref r
                  WHERE r.file_id = f.file_id);
```

Joining to the pointers instead, as in the first query, finds Files referenced only by history.

## 4. Examples

Ids are shortened. Content types are illustrative: the core knows nothing about "document" or
"header-banner"; it only sees `$ref` objects in `data`.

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
  "file": {"$ref": {"file": "F1"}}
}

// fr variant, version V2
{
  "title": "Rapport annuel 2025",
  "summary": "Nos résultats de l'année.",
  "file": {"$ref": {"file": "F2"}}
}
```

**Relationship rows:**

| `version_id` | `file_id` | `metadata` |
|---|---|---|
| `V1` | `F1` | `{"paths": ["$.file"]}` |
| `V2` | `F2` | `{"paths": ["$.file"]}` |

**Indexing.** The Document's indexing hook receives the version, finds its referenced File, looks
up that File's `text-extract` derivative, and reads the text through the storage handler into the
search document's body. The extracted text never sits in `data` or in a database row.

**Replacing the PDF.** The editor uploads a corrected PDF, which becomes a new File `F3`, and
saves the English draft referencing it. Publishing makes that live. The archived `V1` still
references `F1`, so history shows exactly what was published.

**Where it's served from.** A Document will likely also need to say where its File is published,
such as a CDN URL. That's a publication record, not authored content, and is an open question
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

**Content item** `B1`, `contentType` `header-banner`, two variants that share the image:

```json
// en variant, version V7
{
  "headline": "Summer sale",
  "altText": "A beach at sunset",
  "background": {"$ref": {"file": "F5"}},
  "link": {"$ref": {"content": "P1"}}
}

// fr variant, version V8
{
  "headline": "Soldes d'été",
  "altText": "Une plage au coucher du soleil",
  "background": {"$ref": {"file": "F5"}},
  "link": {"$ref": {"content": "P1"}}
}
```

**Relationship rows:**

| table | `version_id` | target | `metadata` |
|---|---|---|---|
| file | `V7` | `F5` | `{"paths": ["$.background"]}` |
| file | `V8` | `F5` | `{"paths": ["$.background"]}` |
| content | `V7` | `P1` | `{"paths": ["$.link"]}` |
| content | `V8` | `P1` | `{"paths": ["$.link"]}` |

**Renditions are found, not referenced.** The banner references only the original `F5`. Whatever
renders the banner asks for `F5`'s derivatives and picks one by `attributes.width`. A new size
can be generated later without editing any content, and deleting `F5` deletes its renditions.

If an editor hand-picks a crop for small screens, that crop is referenced directly, and the
paths in `metadata` say which is which:

```json
"background": {"$ref": {"file": "F5"}},
"backgroundMobile": {"$ref": {"file": "F6"}}
```

**Deleting the image.** `DELETE /files/F5` is a `409`, because both live banner variants
reference it. `GET /files/F5/references` shows the UI which content would break. With
`?force=true` the File, its renditions and the four file rows go. The live banners still hold
the `$ref` in `data` but it now resolves to nothing, and the next save of either banner is
rejected until the editor picks a new background.

## 5. API

These sit beside `/contentitems`, since a File is not a content item.

| Method & path | Request body | Success | Notes |
|---|---|---|---|
| `POST /uploads` | the bytes, with the filename; optional `backend` | `201` | `{ uploadId, hash, sizeBytes, mediaType, matches: [File…] }`. Stages the bytes; creates no File |
| `POST /uploads/{uploadId}/complete` | `{"action": "create"}` or `{"action": "useExisting", "fileId": …}` | `201` + `Location: /files/{fileId}`, or `200` | `404` if the upload is unknown or expired |
| `GET /files?hash={hash}` | — | `200` | Files with this hash, for the duplicate check |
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
- **Publication records.** Where a published File is served from, such as a CDN URL. It's
  produced by publishing, not authored, so it likely belongs in a record the publish step writes
  next to the version rather than in `data`. This depends on the push-publishing question in
  [todo.md §2](todo.md#2-multi-datacenter-scalability).
- **Generating derivatives.** What creates renditions and text extracts, and when: on upload, on
  first reference, or on demand. A derivative made after content was indexed means re-indexing
  the live content that references its source, which depends on the events in
  [todo.md §3](todo.md#3-hooks-and-ordering).
- **Uploading straight to storage.** Whether large uploads can go straight to staging with a
  presigned URL instead of through the application. The server would then rely on the backend to
  verify a hash the client supplies (S3 can verify a SHA-256 checksum on upload).
- **Access control.** Whether some Files are private, and how `GET /files/{fileId}/content`
  decides who may read them.
