# WIP: What happens during publication

> **Work in progress.** These are early ideas, written down so they aren't lost. They haven't
> been reviewed, and nothing here is settled. It builds on
> [files-and-relationships.md](files-and-relationships.md) and the versioning model in
> [content-model-redesign.md](content-model-redesign.md).

Publishing a variant is currently one database operation: the variant's working pointer moves to
live, in one transaction. Some content needs more than that. A Document's PDF, for example, may
have to be uploaded to a CDN when the Document is published. That raises two problems:

1. **Where does publication data live?** For example, the CDN URL of a File once it has been
   uploaded.
2. **How does a publish know not to upload again?** A File may already be at the right place,
   because an earlier version or another content item put it there.

Several content items can use the same File, and each may publish it to a different place.

## 1. Publication data lives beside the version

Publication data is kept in its own tables, not in:

- **content item `data`**, because the publish would then have to write into a version as it goes
  live, or create a new version just to record a URL;
- **the `file` row**, because a File records the original, and several content items can publish
  the same File to different places.

### Publish targets

A **publish target** works like a storage backend: a configured id whose type, such as an S3
bucket behind a CDN, CloudFront or Fastly, selects a handler. The handler uploads, purges, and
owns the shape of the target's data.

```yaml
contented:
  publishing:
    targets:
      cdn-main:
        type: s3-cloudfront
        bucket: contented-public
        distribution: E2ABC…
        base-url: https://cdn.example.com/
```

The core tables stay generic rather than CDN-specific. A CDN is just the first kind of target;
anything particular to one lives in the handler's data.

### Two tables: what's at a target, and who put it there

```sql
-- One object that exists at a publish target
CREATE TABLE file_publication (
  publication_id    uuid        PRIMARY KEY,
  file_id           uuid        NOT NULL REFERENCES file,
  publish_target    text        NOT NULL,   -- a configured target id: 'cdn-main'
  destination_key   text        NOT NULL,   -- where on that target: 'docs/annual-report-2025.pdf'
  target_data       jsonb       NOT NULL,   -- the handler's data: public URL, ETag, CDN object id…
  created_datetime  timestamptz NOT NULL,
  UNIQUE (publish_target, destination_key, file_id)
);

-- Which content versions published, or use, that object
CREATE TABLE content_variant_version_file_publication (
  version_id      uuid NOT NULL REFERENCES content_variant_version ON DELETE CASCADE,
  publication_id  uuid NOT NULL REFERENCES file_publication,
  PRIMARY KEY (version_id, publication_id)
);
```

```mermaid
erDiagram
    FILE ||--o{ FILE_PUBLICATION : "published as"
    FILE_PUBLICATION ||--o{ CONTENT_VARIANT_VERSION_FILE_PUBLICATION : "used by"
    CONTENT_VARIANT_VERSION ||--o{ CONTENT_VARIANT_VERSION_FILE_PUBLICATION : "uses"
```

## 2. How the two problems are answered

**Where the URL lives.** In `file_publication.target_data`, linked to the version that uses it.
The delivery read and the indexer look it up for the live version and add it to the response or
search document, outside `data`, the way system fields sit outside `data`.

**Not uploading again.** The content type's publish hook works out where each File should go, a
target and a destination key, and looks for an existing `file_publication` row. If one exists, it
links the new version to that row and uploads nothing. Version 2 of a Document that still uses the
same PDF in the same place re-links the existing row. How a content type uses these tables is up
to its hooks.

**Current and history** come out of the same tables:

- **Current** publications are those linked to a variant's live version: derived from the
  pointers, as everywhere else, never stored as a flag.
- **History** is every publication linked to any version of the content item: "this Document's
  PDF was at these URLs over time".
- **Cleanup candidates** are publications no live version links to. Whether to purge them from
  the target is the handler's policy.

**Several content items, one File.** Two content items publishing the same File to different
places are two `file_publication` rows. Two publishing it to the same place share one row, each
linked to it.

## 3. Open questions

- **Friendly paths or content-addressed keys.** The handler decides how to build the destination
  key:
  - **Content-addressed** (`files/9f86d0….pdf`): the same File always lands at the same key, so
    it never needs re-uploading or purging, and can be cached forever.
  - **Friendly path** (`docs/annual-report.pdf`): readable, stable URLs, but a replaced PDF is a
    different File at the same key. That's why the uniqueness includes `file_id`, and the handler
    has to purge the CDN. The current object at a key is the newest row for it.
- **When the upload happens.** A CDN upload is slow, external, and can fail.
  - **Before the pointers move.** A prepare phase uploads whatever is missing; then one
    transaction moves the pointers and inserts the publication rows. A failed upload fails the
    publish, and nothing goes live. An object uploaded with no row is harmless and can be cleaned
    up. Live content never points at a URL that doesn't exist yet. This is the current lean.
  - **After commit.** The publish stays fast, but content is live briefly without its URL, and a
    failed upload needs retrying.

  Either way, publish gains phases, which is the phases-or-handlers question in
  [todo.md §3](todo.md#3-hooks-and-ordering). A multi-variant publish means several uploads
  before the one transaction.
- **Unpublish and delete.** Whether unpublishing or deleting content purges its publications from
  the target, or leaves that to cleanup.
- **Publishing content, not just files.** The same shape could record content pushed somewhere at
  publish time, such as a rendered page or a JSON document sent to a CDN or to a live instance.
  That is the push-publishing question in [todo.md §2](todo.md#2-multi-datacenter-scalability).
