# WIP: What happens during publication

> **Work in progress.** These are early ideas, written down so they aren't lost, and haven't
> been reviewed yet. It builds on
> [files-and-relationships.md](files-and-relationships.md) and the versioning model in
> [content-model-redesign.md](content-model-redesign.md).

Publishing a variant is currently one database operation: the variant's working pointer moves to
live, in one transaction. Some content needs more than that. A Document's PDF, for example, may
have to be uploaded to a CDN when the Document is published. That raises two problems:

1. **Where does publish-time data live?** For example, the CDN URL of a File once it has been
   uploaded.
2. **How does a publish know not to do the work again?** A File may already be on the CDN,
   because an earlier publish put it there.

Publishing is built in two phases:

- **Phase 1: synchronous publish.** The publish call runs the content type's publish hooks, then
  makes the content live, and responds `200` when everything is done. It may take a little while.
  [§1](#1-publish-records) and [§2](#2-phase-1-synchronous-publish).
- **Phase 2: long-running publish.** Publishes that are tracked as jobs, and can be cancelled and
  resumed. Only outlined here ([§3](#3-phase-2-long-running-publish)).

## 1. Publish records

A **publish record** is freeform publish-time data that a content type's publish hook can read,
create and update. A content item can have many, at the scope of the content item, a variant, or
a version.

```sql
CREATE TABLE publish_record (
  record_id         uuid        PRIMARY KEY,
  identifier        uuid        NOT NULL REFERENCES content_item ON DELETE CASCADE,
  variant_id        uuid        REFERENCES content_variant ON DELETE CASCADE,          -- null: content-item scope
  version_id        uuid        REFERENCES content_variant_version ON DELETE SET NULL, -- the version that last wrote it
  kind              text        NOT NULL,   -- the hook's namespace: 'cdn-file'
  record_key        text        NOT NULL,   -- the hook's key within it: 'cdn-main:$.file'
  data              jsonb       NOT NULL,   -- freeform, owned by the hook
  created_datetime  timestamptz NOT NULL,
  updated_datetime  timestamptz NOT NULL
);

-- one record per scope, kind and key, so a hook can find and update its own
CREATE UNIQUE INDEX ON publish_record
  (identifier, coalesce(variant_id, '00000000-0000-0000-0000-000000000000'), kind, record_key);
```

### Why not a field on the version

The alternative is a `publicationData` field on the published version. Publish records are
preferred because:

- **Versions stay unchanged once live.** A publish-time field that hooks write, and might rewrite
  later, would make live and archived versions mutable.
- **Records outlive versions.** "Has this File been published before, and where?" is a question
  about the variant's publishing history, not about one version. A record answers it with one
  lookup. A field would mean finding and reading the previous live version, which may have been
  unpublished.
- **Several records, at several scopes.** A field is one blob per version.

### Example: a Document's PDF on a CDN

The Document's publish hook keeps one `cdn-file` record per File it publishes:

```json
{
  "fileId": "F1",
  "target": "cdn-main",
  "path": "docs/annual-report-2025.pdf",
  "url": "https://cdn.example.com/docs/annual-report-2025.pdf",
  "previousUrls": []
}
```

On publish, the hook looks up its records for the variant:

1. **No record:** the File has never been published. Upload it and create the record.
2. **A record with the same File and path:** it's already on the CDN. Skip the upload.
3. **A record whose path changed:** upload to the new path, set up a redirect from the old path
   the record still holds, and update the record, moving the old URL into `previousUrls`.

Indexing reads the records for the live version's variant, so the search document carries the
CDN URL.

The lookup in steps 2 and 3 also makes the hook **idempotent**: running it twice does the work
once. That matters for retries, and for phase 2.

### Publish targets

Where a hook publishes to is configured, like storage backends: an id whose type selects a
handler that uploads, purges and redirects.

```yaml
publishing:
  targets:
    cdn-main:
      type: s3-cloudfront
      bucket: example-public
      distribution: E2ABC…
      base-url: https://cdn.example.com/
```

## 2. Phase 1: synchronous publish

`POST .../publish` does all its work before it responds:

1. **Run the publish hooks** for each variant being published: uploads, publish records, anything
   else the content type needs. No database transaction is held open while external work runs.
2. **Commit in one transaction:** for every variant in the publish, move the working pointer to
   live and write the publish records. This is the same pointer move as before, with the hooks'
   results added.
3. **After commit, re-index** the variants that went live.
4. **Respond `200`.**

**A multi-variant publish stays atomic.** All its variants go live in the one transaction in
step 2. This matters for a shared `zxx` base layer
([content-model-redesign.md §4](content-model-redesign.md#4-optional-extension-a-shared-base-layer)):
publishing `zxx` with `fr` and `de` has to land together, because the `fr` and `de` search
documents are built from their own data merged with `zxx`, and are re-indexed once it lands.
Publishing `zxx` on its own changes what every language variant merges with, so all of them are
re-indexed.

**If a hook fails, nothing goes live.** The publish responds with an error and no pointer moves.
Anything a hook already uploaded is harmless: the next attempt finds it through the publish
record and doesn't upload it again.

**If the draft changed while the hooks ran,** for example a concurrent edit or a second publish,
the commit in step 2 finds that the working pointer no longer names the version the hooks ran
for, and the publish fails with a `409`.

**The limit of phase 1** is time. A publish that uploads large files to several targets can take
longer than an HTTP client, proxy or editor will wait. That's what phase 2 is for.

## 3. Phase 2: long-running publish

To be designed. The direction so far:

- **A publish becomes a job.** A `publish_job` table records the variants and versions being
  published, a status (`QUEUED`, `RUNNING`, `CANCELLING`, `SUCCEEDED`, `FAILED`, `CANCELLED`),
  and any error. It is domain state, owned by this application, whatever runs the jobs.
- **`202 Accepted`.** A publish whose hooks have long-running work responds `202` with
  `Location: /publishjobs/{jobId}`, which the UI polls. A publish with no such work can still
  finish inside the request and respond `200`.
- **Track, cancel, resume.** Jobs survive a restart and resume. Cancelling is cooperative: hooks
  check for it between steps, and anything already uploaded is reused or cleaned up, because the
  hooks are idempotent. Once the final commit starts, it's too late to cancel.
- **The version being published is frozen.** Starting a job takes the version off the working
  pointer so it can't be edited mid-publish; the next edit starts a new draft. A version a job
  is publishing has a derived `PUBLISHING` state.
- **One job in flight per variant.** A second publish of the same variant is a `409` until the
  first finishes. Letting the newer one replace it is a possible later option.
- **A multi-variant job still commits together,** for the same reason as in phase 1.
- **The job engine.** Something has to pick jobs up after a restart, notice a worker that died,
  and retry. Rather than build that, use a library underneath the `publish_job` table:
  - **db-scheduler** (the lean): tasks in one Postgres table, cluster-safe, heartbeats to detect
    dead executions, a Spring Boot 4 starter, and a small footprint. It would also serve as the
    scheduler for time-based work ([§4](#4-open-questions)).
  - **JobRunr**: more features, including a dashboard, and Spring Boot 4 support from 8.3, but
    some features are in its paid Pro edition.
  - **Temporal**, if publishing grows into multi-step workflows across datacenters
    ([todo.md §2](todo.md#2-multi-datacenter-scalability)). It needs its own cluster to run.

  Either library needs a spike to confirm it works with Java 25 and Spring Boot 4.

## 4. Open questions

- **Post-computed state.** Publish-time data that changes later without a publish, such as a
  status derived from dates passing. Something has to run when the date passes, so this needs a
  scheduler, which would also serve scheduled publishing ("go live at 9am").
- **Friendly paths or content-addressed keys.** How a hook builds the CDN path:
  - **Content-addressed** (`files/9f86d0….pdf`): the same File always lands at the same path, so
    it never needs re-uploading or purging, and can be cached forever.
  - **Friendly path** (`docs/annual-report.pdf`): readable, stable URLs, but a replaced PDF is a
    different File at the same path, so the CDN has to be purged.
- **Shared Files across content items.** Each content item keeps its own publish records, so two
  Documents publishing the same File to the same path each upload it once unless the hook also
  checks the target itself, or uses content-addressed paths.
- **Unpublish and delete.** Whether unpublishing or deleting content removes what its publish
  hooks put on a target, or leaves that to cleanup.
- **Hooks and ordering.** Publish now has a hook phase before its commit, which is part of the
  phases-or-handlers question in [todo.md §3](todo.md#3-hooks-and-ordering).
- **Publishing content, not just files.** The same records could cover content pushed somewhere
  at publish time, such as a rendered page sent to a CDN or to a live instance. That is the
  push-publishing question in [todo.md §2](todo.md#2-multi-datacenter-scalability).
