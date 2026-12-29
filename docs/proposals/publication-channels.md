# Publication channels

How content moves from being written, to being reviewed, to being public.

This is an evolution of the design in the other proposals, the **base design** here: the content
model in [content-model-redesign.md](content-model-redesign.md), its API in
[api-proposal.md](api-proposal.md), [files-and-relationships.md](files-and-relationships.md), and
the publishing sketch in [WIP_publishing.md](WIP_publishing.md). Those describe a system where a
variant is either live or not, and they stand on their own. This document adds stages between the
draft and the public, and describes what changes in each of them as a result.

A **channel** is a named place content is published to. There are two to begin with:

- **`preview`**: where a version is reviewed before readers see it.
- **`public`**: what readers see.

They are ordered: `preview` comes before `public`, and nothing reaches `public` without also being
in `preview`.

Channels are stages for content, not software environments: one instance of the service holds
all of them. Nor are they output formats such as web, mobile or email.

The short version:

- **What changes, and what doesn't,** is summarized in [§1](#1-what-changes).
- **A channel is a pointer.** For each variant, a channel names the one version it currently
  shows. It replaces the base design's single `live` pointer ([§2](#2-model)).
- **Publishing points a channel at a version.** Promoting from `preview` to `public` points
  `public` at the version `preview` already shows. Nothing is copied ([§3](#3-publishing)).
- **Publishing to a channel publishes to every channel before it,** so going straight to `public`
  updates `preview` too ([§3](#channels-are-ordered)).
- **Channels never mix.** Merging, references and search are all resolved within one channel
  ([§4](#4-everything-resolves-within-one-channel)).
- **More channels,** in sequence or in parallel, are configuration that can come later
  ([§6](#6-more-channels-later)).
- **The counter-proposal** is a separate instance per environment, with content pushed between
  them ([§9](#9-counter-proposal-push-publish)).

## 1. What changes

| | Base design | With channels |
|---|---|---|
| What a variant points at | a `live` and a `working` version | a `working` version, and one version per channel ([§2](#2-model)) |
| States | `WORKING`, `LIVE`, `ARCHIVED` | `WORKING`, `PUBLISHED`, `ARCHIVED`, plus the list of channels ([§2](#state)) |
| Publish | draft → live | draft → a channel and every channel before it ([§3](#3-publishing)) |
| Promote | — | one channel → a later one ([§3](#3-publishing)) |
| Unpublish | clear the live pointer | remove the variant from one channel ([§3](#3-publishing)) |
| Base layer merge | live over live | versions in the same channel ([§4](#4-everything-resolves-within-one-channel)) |
| Search | one index of live versions | one index per channel ([§4](#4-everything-resolves-within-one-channel)) |
| Publish records | belong to a version | the same, and can be specific to a channel ([§4](#publish-records)) |
| What protects a File or content item from deletion | a reference from the live or working version | a reference from the working version or any channel ([§4](#usage-and-deletion)) |
| API | `…/live`, `{ working, live }` | the channel is named in the path, and in the response ([§7](#7-api)) |

**What stays the same:** content items, language variants and versions; the working draft as the
only thing that can be edited; state derived from pointers; publishing as a pointer move; Files,
uploads, `$ref` references and the relationship tables; and which hooks each content type
supplies.

The base design's `live` is what this document calls `public`.

## 2. Model

In the base design a variant has two pointers, `working_version_id` and `live_version_id`. The
working pointer stays. The live pointer becomes a row per channel in a new table:

```sql
CREATE TABLE content_variant_channel (
  variant_id          uuid        NOT NULL REFERENCES content_variant ON DELETE CASCADE,
  channel             text        NOT NULL,   -- a configured channel id: 'preview', 'public'
  version_id          uuid        NOT NULL REFERENCES content_variant_version,
  published_datetime  timestamptz NOT NULL,   -- when this channel was pointed at this version
  PRIMARY KEY (variant_id, channel)
);
CREATE INDEX ON content_variant_channel (version_id);
```

```mermaid
erDiagram
    CONTENT_ITEM ||--|{ CONTENT_VARIANT : "one row per language"
    CONTENT_VARIANT ||--o{ CONTENT_VARIANT_VERSION : "history"
    CONTENT_VARIANT |o--o| CONTENT_VARIANT_VERSION : "working_version_id"
    CONTENT_VARIANT ||--o{ CONTENT_VARIANT_CHANNEL : "at most one row per channel"
    CONTENT_VARIANT_VERSION ||--o{ CONTENT_VARIANT_CHANNEL : "shown in"
```

The primary key keeps the invariant the live pointer had: a variant shows **at most one version
per channel**. Several channels can show the same version.

### The working draft is not a channel

The draft changes on every save. A version in a channel never changes. Keeping them apart is what
makes `preview` worth having: reviewers look at a fixed version while the author carries on
editing. All three can differ at once:

| Pointer | Version | |
|---|---|---|
| `working` | `V3` | being edited |
| `preview` | `V2` | being reviewed |
| `public` | `V1` | what readers see |

Letting authors see their own draft in the frontend would be useful too ([§8](#8-open-questions)),
but it wouldn't replace `preview`. Someone approving content needs a version that can't change
after they approve it.

### State

A version can now be in several channels, so the base design's `LIVE` no longer describes it. It
becomes `PUBLISHED`, with the channels listed beside it. State is still derived from the pointers:

| Pointed to by | `state` | `channels` | Mutable? |
|---|---|---|---|
| `working_version_id` | `WORKING` | `[]` | yes |
| one or more channels | `PUBLISHED` | for example `["preview", "public"]` | no |
| nothing | `ARCHIVED` | `[]` | no |

## 3. Publishing

The base design has one move, from draft to live. With channels, a publish names where it's going,
and a version can be moved on from one channel to the next:

| Operation | What happens, inside one transaction |
|---|---|
| **Publish the draft** to a channel | point that channel, and every channel before it, at the working version, and set `working_version_id` to null. The next edit starts a new draft |
| **Promote** from one channel to a later one | point the target channel, and any between the two, at the version the source channel shows. The working draft is untouched |
| **Unpublish** from a channel | delete that channel's row. `409` if a later channel still shows the variant |

```mermaid
flowchart LR
    subgraph s1["1. draft V2 is ready"]
        A["working → V2<br/>preview → V1<br/>public → V1"]
    end
    subgraph s2["2. in review"]
        B["working → ∅<br/>preview → V2<br/>public → V1"]
    end
    subgraph s3["3. promoted"]
        C["working → ∅<br/>preview → V2<br/>public → V2"]
    end
    s1 -- "publish draft to preview" --> s2
    s2 -- "promote preview to public" --> s3
```

What readers get is exactly the version that was reviewed, because promotion moves a pointer to
the same row.

### Channels are ordered

Publishing to a channel includes every channel before it. An editor who doesn't need a review
publishes the draft straight to `public`, and `preview` moves to the same version in the same
transaction:

| | `working` | `preview` | `public` |
|---|---|---|---|
| before | `V3` | `V2` | `V1` |
| after publishing the draft to `public` | ∅ | `V3` | `V3` |

So `preview` always shows either what is `public` or something newer, never something older.
Unpublishing keeps to the same rule: a variant is taken out of `public` before it can be taken out
of `preview`.

### What this means for the publish flow

The synchronous publish in [WIP_publishing.md §2](WIP_publishing.md#2-phase-1-synchronous-publish)
keeps its steps: run the hooks, commit, re-index, respond `200`. What changes in each:

- **Several variants publish together.** A publish that lists `zxx`, `fr` and `de` moves all their
  pointers in one transaction, in every channel it reaches.
- **Publish hooks run before the commit,** once for each channel being updated, and are told which
  one. A failed hook means no pointer moves in any channel.
- **If the source moved while the hooks ran,** the publish is a `409`. The source is the working
  pointer or, for a promotion, the source channel's pointer.
- **After the commit,** each updated channel's index is updated.

## 4. Everything resolves within one channel

A reader of a channel sees only what is in that channel. There is no falling back to another one.

- **Shared base layer.** The `fr` document in `preview` is `preview`'s `fr` version merged with
  `preview`'s `zxx` version, where the base design merges live with live. Publishing `zxx` to a
  channel therefore re-indexes every language in that channel. The merge rules, and the
  `VariantMerger` beans that apply them, are unchanged.
- **References.** A `$ref` to a content item still names its `identifier`. Which version to follow is
  decided by the channel it's read in. A banner in `public` linking to a page that is only in
  `preview` has a link that doesn't resolve in `public`. The service doesn't check for this when
  publishing; the frontend handles a reference that isn't there.
- **Search.** Each channel has its own index, built by the same indexing hooks. A separate index
  means a query against `public` can't return a preview document because a filter was forgotten.
  Rebuilding an index walks the versions in one channel, instead of all live versions.

### Publish records

A publish record belongs to a version ([WIP_publishing.md §1](WIP_publishing.md#1-publish-records)),
so it goes wherever the version goes. Publishing a Document to `preview` uploads its PDF and creates
the record. Promoting that version to `public` finds the record already there, and nothing is
uploaded again. Meanwhile, the version `public` was showing kept its own record.

Some publish-time data may differ between channels, such as a PDF uploaded to a separate preview
location. For that, `publish_record` gains an **optional** channel, which the hook sets when it
needs to:

```sql
-- publish_record adds:
  channel  text,   -- null: applies in every channel

-- and the unique key becomes:
CREATE UNIQUE INDEX ON publish_record (version_id, coalesce(channel, ''), kind, record_key);
```

- **Each File needs its own path on the CDN.** If a new PDF took over the old one's path,
  publishing it to `preview` would replace the one `public` is still serving.
- **Files published to a public CDN aren't private.** Anyone with the URL can fetch the PDF while
  its Document is only in `preview`. Content that has to stay private until then needs a separate
  preview target.

### Usage and deletion

A File is not in a channel. It is available to any version that references it. The relationship
tables don't change either, since they record references per version.

What changes is which references count. Deleting a File or content item is a `409` if the working
version, **or a version in any channel**, references it. Archived versions still don't protect a
target. The usage query in
[files-and-relationships.md §3](files-and-relationships.md#usage-and-orphan-queries) becomes:

```sql
SELECT cv.identifier, cv.language, r.version_id,
       CASE WHEN r.version_id = cv.working_version_id THEN 'WORKING' ELSE 'PUBLISHED' END AS state,
       array_remove(array_agg(c.channel), NULL) AS channels
FROM content_variant_version_file_ref r
JOIN content_variant_version v ON v.version_id = r.version_id
JOIN content_variant cv ON cv.variant_id = v.variant_id
LEFT JOIN content_variant_channel c ON c.version_id = r.version_id
WHERE r.file_id = :fileId
  AND (r.version_id = cv.working_version_id OR c.version_id IS NOT NULL)
GROUP BY cv.variant_id, r.version_id;
```

The `…/references` endpoints return `state` and `channels` for each reference.

## 5. Configuration

Channels are configured by id, like storage backends:

```yaml
publishing:
  channels:
    preview:
      index: content-preview
      targets: [cdn-main]
    public:
      after: [preview]
      index: content-public
      targets: [cdn-main]
```

- **`after`** sets the order: the channels that come directly before this one.
- **`targets`** are the publish targets the channel's hooks use. Channels can share one, as here, or
  have their own.

Channel ids are permanent: an id can't be renamed or removed while any variant has a version in
that channel. Publishing to an unknown channel is a `400`.

## 6. More channels later

The table already holds any number of channels, so adding one is configuration, plus indexing the
content published to it. `after` can describe a sequence or parallel stages:

```yaml
    legal-review:
      after: [preview]
    brand-review:
      after: [preview]
    public:
      after: [legal-review, brand-review]
```

Publishing to `public` would then reach all four. Whether a channel can instead **require** that a
version is already in the channels before it, so that a review can't be passed through
automatically, is a rule to design when there is such a channel.

## 7. API

What changes in [api-proposal.md](api-proposal.md). Endpoints not listed keep their behaviour.

| Base design | With channels | Notes |
|---|---|---|
| `POST /contentitems/{identifier}/publish` with `{ languages }` | the same path, with `{ languages, channel }` | publishes the listed variants' drafts to the channel and every channel before it. `409` if any has no draft |
| — | the same path, with `{ languages, from, channel }` | promotes, for example from `preview` to `public`. `409` if any listed variant has nothing in `from`; `400` if `from` doesn't come before `channel` |
| `POST …/variants/{language}/publish` with no body | the same path, with `{ channel }` or `{ from, channel }` | one variant |
| `GET …/variants/{language}/live` | `GET …/variants/{language}/channels/{channel}` | the delivery read. `404` if the variant has nothing in the channel |
| — | `DELETE …/variants/{language}/channels/{channel}` | unpublish, `204`. `409` if a later channel still shows the variant. The base design describes unpublishing but has no endpoint for it |
| `POST /search/withcontent` | `POST /channels/{channel}/search/withcontent` | searches one channel's index |

- **`channel` is required**, like `language`. Nothing becomes public because a client left a
  field out. The response lists every channel that was updated.
- **The channel is in the path of every delivery read**, so access to `preview` can be restricted
  by URL.
- **The variant envelope** `{ language, working, live }`, returned by both the content-level and
  variant-level `GET`, becomes:

  ```json
  {
    "language": "fr",
    "working": { … },
    "channels": {
      "preview": { … },
      "public": { … }
    }
  }
  ```

  A channel the variant isn't published to is `null`.
- **A version's response,** and each entry in a variant's history, carries `state` and
  `channels`, as in [§2](#state).

## 8. Open questions

- **Publishing several content items together.** Promoting a page along with everything it links
  to. A publish covers one content item today.
- **Previewing the unpublished draft.** How an author sees the current draft in the frontend before
  publishing it to `preview`. The lean is to show the draft only for the item being edited, and
  resolve everything it references in `preview`. Drafts aren't indexed, so a draft wouldn't appear
  in lists or search.
- **Who may publish where.** Publishing to `public` probably needs a different permission from
  publishing to `preview`, as does reading `preview`.
- **Channel history.** A channel row records only the current version. "What was public last
  March" needs the publish log from
  [content-model-redesign.md §2](content-model-redesign.md#what-it-costs), with a channel on each
  entry.

## 9. Counter-proposal: push publish

Run a separate instance of the service for each environment. Authors work in the preview
instance, and publishing **pushes** content from there to the public instance, which has its own
database, index and files.

**What it does better:**

- **Isolation.** Drafts and preview content are never in the public system, so no bug or missing
  permission there can expose them.
- **Independence.** Load, outages and deployments on one side don't affect the other.
- **A simpler model.** Each instance needs only the base design's working and live pointers.

**What it needs that channels don't:**

- **An import path** that keeps the sender's ids, which are otherwise always server-generated.
- **Ordered or bundled pushes.** Referenced Files and content items must arrive before what
  references them, and variants that publish together must land together.
- **Delivery handling.** Retries, partial failures, and pushing unpublishes and deletes as well as
  publishes.
- **Reconciliation.** A way to find and repair differences between the instances.
- **Compatible versions** of the service and its content types on both sides.

With channels, none of this is needed, because there is one instance and one database.

**Why channels are preferred:** they give the same editorial workflow for much less machinery.
Push publish becomes the better choice if public content has to be kept physically separate from
authoring, for example by a security or compliance rule. Choosing channels doesn't rule it out: a
remote instance could later be a publish target of a channel.
