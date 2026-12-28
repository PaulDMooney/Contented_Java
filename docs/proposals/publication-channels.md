# Publication channels

How content moves from being written, to being reviewed, to being public. This builds on the
versioning model in [content-model-redesign.md](content-model-redesign.md) and the publishing
sketch in [WIP_publishing.md](WIP_publishing.md).

A **channel** is a named place content is published to. There are two to begin with:

- **`preview`**: where a version is reviewed before readers see it.
- **`public`**: what readers see.

They are ordered: `preview` comes before `public`, and nothing reaches `public` without also being
in `preview`.

Channels are stages for content, not software environments: one instance of the service holds
all of them. Nor are they output formats such as web, mobile or email.

The short version:

- **A channel is a pointer.** For each variant, a channel names the one version it currently
  shows. It replaces the single `live` pointer ([§1](#1-model)).
- **Publishing points a channel at a version.** Promoting from `preview` to `public` points
  `public` at the version `preview` already shows. Nothing is copied ([§2](#2-publishing)).
- **Publishing to a channel publishes to every channel before it,** so going straight to `public`
  updates `preview` too ([§2](#channels-are-ordered)).
- **Channels never mix.** Merging, references, search and published files are all resolved within
  one channel ([§3](#3-everything-resolves-within-one-channel)).
- **More channels,** in sequence or in parallel, are configuration that can come later
  ([§5](#5-more-channels-later)).
- **The counter-proposal** is a separate instance per environment, with content pushed between
  them ([§8](#8-counter-proposal-push-publish)).

## 1. Model

The redesign's variant has two pointers, `working_version_id` and `live_version_id`. The working
pointer stays. The live pointer becomes a row per channel:

```sql
-- content_variant loses live_version_id and keeps working_version_id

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

If previewing only ever meant "show me the current draft", the working pointer would be enough
and `preview` wouldn't need to be a channel.

### State

A version can now be in several channels, so a single `LIVE` state no longer describes it. State
is still derived from the pointers:

| Pointed to by | `state` | `channels` | Mutable? |
|---|---|---|---|
| `working_version_id` | `WORKING` | `[]` | yes |
| one or more channels | `PUBLISHED` | for example `["preview", "public"]` | no |
| nothing | `ARCHIVED` | `[]` | no |

## 2. Publishing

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

### What carries over

The rest of the publish design carries over:

- **Several variants publish together.** A publish that lists `zxx`, `fr` and `de` moves all their
  pointers in one transaction, in every channel it reaches.
- **Publish hooks run before the commit,** once for each channel being updated, and are told which
  one. A failed hook means no pointer moves in any channel.
- **If the source moved while the hooks ran,** the publish is a `409`. The source is the working
  pointer or, for a promotion, the source channel's pointer.

## 3. Everything resolves within one channel

A reader of a channel sees only what is in that channel. There is no falling back to another one.

- **Shared base layer.** The `fr` document in `preview` is `preview`'s `fr` version merged with
  `preview`'s `zxx` version. Promoting `zxx` changes every language in the target channel, and
  only there.
- **References.** A `$ref` to a content item names its `identifier`. Which version to follow is
  decided by the channel it's read in. A banner in `public` linking to a page that is only in
  `preview` has a link that doesn't resolve in `public`. The service doesn't check for this when
  publishing; the frontend handles a reference that isn't there.
- **Search.** Each channel has its own index, built by the same indexing hooks. A separate index
  means a query against `public` can't return a preview document because a filter was forgotten.
  Publishing to a channel re-indexes that channel.
- **Publish records and targets.** Publish records gain a `channel`, which joins their unique key.
  Each channel names its own publish targets, so a preview PDF goes to a preview location, and its
  URL never appears in `public`.

Files themselves are not in a channel. A File is available to any version that references it, and
only its published copies belong to a channel.

**Deletion protection** covers every channel. Deleting a File or content item is a `409` if the
working version, or a version in any channel, references it. Archived versions still don't
protect a target.

## 4. Configuration

Channels are configured by id, like storage backends:

```yaml
publishing:
  channels:
    preview:
      index: content-preview
      targets: [cdn-preview]
    public:
      after: [preview]
      index: content-public
      targets: [cdn-main]
```

`after` sets the order: the channels that come directly before this one.

Channel ids are permanent: an id can't be renamed or removed while any variant has a version in
that channel. Publishing to an unknown channel is a `400`.

## 5. More channels later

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

## 6. API

Changes to [api-proposal.md](api-proposal.md):

| Method & path | Request body | Success | Notes |
|---|---|---|---|
| `POST /contentitems/{identifier}/publish` | `{ languages: ["zxx", "fr"], channel: "preview" }` | `200` | publishes the listed variants' drafts to the channel and every channel before it. `409` if any has no draft |
| the same | `{ languages: ["zxx", "fr"], from: "preview", channel: "public" }` | `200` | promotes. `409` if any listed variant has nothing in `from`; `400` if `from` doesn't come before `channel` |
| `POST …/variants/{language}/publish` | the same, without `languages` | `200` | one variant |
| `GET …/variants/{language}/channels/{channel}` | — | `200` | the delivery read, replacing `…/live`. `404` if the variant has nothing in the channel |
| `DELETE …/variants/{language}/channels/{channel}` | — | `204` | unpublish. `409` if a later channel still shows the variant |
| `POST /channels/{channel}/search/withcontent` | a search query | `200` | searches one channel's index, replacing `/search/withcontent` |

- **`channel` is required**, like `language`. Nothing becomes public because a client left a
  field out. The response lists every channel that was updated.
- **The channel is in the path of every delivery read**, so access to `preview` can be restricted
  by URL.
- **The variant envelope** `{ language, working, live }` becomes:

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
- **A version's response** carries `state` and `channels`, as in [§1](#state).

## 7. Open questions

- **Publishing several content items together.** Promoting a page along with everything it links
  to. A publish covers one content item today.
- **Previewing the unpublished draft.** Whether an author can also see the current draft rendered,
  before publishing it to `preview`, and which channel its references and base layer resolve in.
- **Who may publish where.** Publishing to `public` probably needs a different permission from
  publishing to `preview`, as does reading `preview`.
- **Channel history.** A channel row records only the current version. "What was public last
  March" needs the publish log from
  [content-model-redesign.md §2](content-model-redesign.md#what-it-costs), with a channel on each
  entry.

## 8. Counter-proposal: push publish

Run a separate instance of the service for each environment. Authors work in the preview
instance, and publishing **pushes** content from there to the public instance, which has its own
database, index and files.

**What it does better:**

- **Isolation.** Drafts and preview content are never in the public system, so no bug or missing
  permission there can expose them.
- **Independence.** Load, outages and deployments on one side don't affect the other.
- **A simpler model.** Each instance needs only the redesign's working and live pointers.

**What it needs that channels don't:**

- **An import path** that keeps the sender's ids, which are otherwise always server-generated.
- **Ordered or bundled pushes.** Referenced Files and content items must arrive before what
  references them, and variants that publish together must land together.
- **Delivery handling.** Retries, partial failures, and pushing unpublishes and deletes as well as
  publishes.
- **Reconciliation.** A way to find and repair differences between the instances.
- **Compatible versions** of the service and its content types on both sides.

With channels, each of these is a transaction or a query in one database.

**Why channels are preferred:** they give the same editorial workflow for much less machinery.
Push publish becomes the better choice if public content has to be kept physically separate from
authoring, for example by a security or compliance rule. Choosing channels doesn't rule it out: a
remote instance could later be a publish target of a channel.
