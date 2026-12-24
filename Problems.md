# NIP-1971: Problem Tracking
Kinds: `31971`,`1418`, `1419`. 

A problem is an addressable event. Its identity is its coordinate:

`31971:<problem creator pubkey>:<d>`

Problems form a tree structure. The root problem articulates the scope of the tree, usually one per Rocket or project. Everything below it is a problem that fits inside that scope. 

Problem revisions form a linked list or chain. Each revision tags what it was based on.

## Event Structure (kind 31971)
### Identification and content
| RFC 2119 | Description | Spec or Example |
|---|---|---|
| MUST | One sentence describing the problem (a tldr), used as the title in clients. ≤ 140 characters. | `["title", "<up to 140 characters>"]` |
| SHOULD | A free-form description of the problem. MAY be empty. | `.content` |
| MUST | Identifier. 64 lowercase hex characters, generated at random. Never derive it from the title. | `["d", "<64 hex>"]` |


### Tree

| RFC 2119 | Description | Spec or Example |
|---|---|---|
| MUST | Root coordinate of the problem tree (this event's own coordinate if root). | `["A", "31971:<pubkey>:<d>", "<relay hint>"]` |
| MUST | One per parent. Omitted for root. | `["a", "31971:<pubkey>:<d>", "<relay hint>"]` |

### Lifecycle
| RFC 2119 | Description | Spec or Example |
|---|---|---|
| MUST | Lifecycle status, see *Lifecycle*. | `["status", "<draft \| rfm \| big \| children \| open \| claimed \| patched \| closed">]` |
| SHOULD | Status to give children of this problem when they are created. | `["child_status", "<rfm \| open>"]` |
| MUST when `status` is `claimed` | If a maintainer wishes to ratify a claim. Exactly one. | `["claim", "<claim event ID>", "<claimant pubkey>"]` |
| MUST when `status` is `patched` | A solution waiting for review. | `["patch", "<solution event ID>", "<solution author pubkey>"]` |

### Maintainers
| RFC 2119 | Description | Spec or Example |
|---|---|---|
| SHOULD | A maintainer pubkey. One tag per maintainer; clients SHOULD copy the parent's list to begin with. | `["p", "<maintainer pubkey>", "<relay hint>", "maintainer"]` |

### Revision Chain
Applicable to any `31971` event which is a revision of a previous version of the same problem.

| RFC 2119 | Description | Spec or Example |
|---|---|---|
| MUST | The problem's origin coordinate: the creator's pubkey and `d`, even when someone else publishes the revision. | `["a", "31971:<creator pubkey>:<d>", "", "origin"]` |
| MUST | Event ID of the genesis (first) version of this problem. | `["e", "<genesis event ID>", "<relay hint>", "genesis", "<author>"]` |
| MUST | Event ID of the revision this event replaces. Equal to the `genesis` value when this is the coordinate's second revision. | `["e", "<previous event ID>", "<relay hint>", "previous", "<author>"]` |

### Notifications etc
| RFC 2119 | Description | Spec or Example |
|---|---|---|
| OPTIONAL | Current Bitcoin block when this event was published. | `["bitcoin", "<height>:<hash>"]` |
| OPTIONAL | Any Rocket(s) this problem applies to. | `["a", "31108:<pubkey>:<rocket name>"]` |
| OPTIONAL | Pubkey of the author, if this is a revision by someone other than the author. | `["p", "<pubkey>", "<relay hint>"]` |
| OPTIONAL | Tags such as repository, references to other problems. | `["repo", "30617:<pubkey>:<d>"]` `["a", "31971:<pubkey>:<d>", "mention"]` |


## Event Structure (kind 1418 & 1419)

This section is not yet complete. 

| Kind | Meaning | `.content` |
|---|---|---|
| `1418` | **Claim**: "I am working on this problem." | What the claimant plans to do. MAY be elided. |
| `1419` | **Solution**: "Here is my work, please review it." | How the work solves the problem. |

Both are regular events that anyone may publish. 

These are notifications from a participant to save others from duplicating their work. Only the creator or a maintainer changes the problem itself, by publishing a new `31971` revision. A solution does not strictly require a prior claim. A new participant who is not known in the community and not in the problem author's or maintainers web of trust SHOULD introduce themselves to the community before claiming a problem.

Clients SHOULD optimistically assume a status change based on these events if the participant is in the web of trust.

| RFC 2119 | Kinds | Description | Spec or Example |
|---|---|---|---|
| MUST | both | The problem's **origin** coordinate, even when the current revision was published by a maintainer. Exactly one `a` tag. | `["a", "31971:<creator pubkey>:<d>", "<relay hint>"]` |
| MUST | both | The revision that was current when this event was published. Exactly one `e` tag. | `["e", "<revision event ID>", "<relay hint>", "<revision author>"]` |
| MUST | both | The problem's creator. | `["p", "<creator pubkey>", "<relay hint>"]` |
| SHOULD | both | The revision's author, when that is not the creator. | `["p", "<revision author>", "<relay hint>"]` |
| MUST, if the work has a URI | `1419` | Where the work is: a pull request, commit, release, document, etc. One tag per link. Links in `.content` do not replace it. | `["r", "<URI>"]` |

```jsonc
{
  "kind": 1419,
  "content": "Adds the missing claim handling, with tests.",
  "tags": [
    ["a", "31971:<creator pubkey>:<d>", "<relay hint>"],
    ["e", "<revision event ID>", "<relay hint>", "<revision author>"],
    ["p", "<creator pubkey>", "<relay hint>"],
    ["r", "https://github.com/<owner>/<repo>/pull/1"]
  ]
}
```

A claim has the same shape with `kind` `1418` and no `r` tag.

Clients MUST match these events to a problem by the `a` coordinate. The `e` tag
records what the author was looking at; its target may be gone from relays, and
that alone MUST NOT invalidate the claim or solution.

### Claiming

1. A participant publishes a `1418` event.
   * If the problem is `open` or `patched`, the claim takes effect immediately
     and the claimant MAY start work without waiting for a maintainer.
   * If the problem is `rfm`, it is not ready to be claimed. Participants SHOULD
     comment on it instead, and claim it once a maintainer moves it to `open`.
   * Participants SHOULD NOT claim a problem in any other status, except a
     `claimed` problem whose recorded claim has ended.
2. The creator or a maintainer SHOULD acknowledge the claim by publishing a
   revision with `status` `claimed` and the `claim` tag. Maintainers who want to
   work on a problem publish a `1418` event like anyone else.

A claim lasts 24 hours: it expires at its `created_at` + 86400 seconds.
Acknowledging it does not extend it. To continue, the claimant publishes a new
claim.

A claim ends early when:

* the claimant **gives it up** by publishing a
  [NIP-09](https://github.com/nostr-protocol/nips/blob/master/09.md) deletion
  request for it: `["e", "<claim event ID>"]`, `["k", "1418"]`. A claim that is
  merely missing from a relay has not been given up;
* a newer revision of the problem has the status `draft`, `rfm`, `big`,
  `children`, `patched` or `closed`;
* a newer revision names a different claim in its `claim` tag; or
* a maintainer releases it, by replacing a `claimed` revision that names it with
  an `open` one.

Any other revision, such as a corrected description, leaves claims in effect.

When several claims are in effect, the one named in the current revision's
`claim` tag wins. Otherwise the earliest `created_at` wins, and equal timestamps
are decided by the lowest event ID. Clients MUST ignore a claim dated in the
future, or dated before the revision it references when that revision is
available.

Clients MUST treat a `claimed` problem whose recorded claim has ended as
available. The creator or a maintainer SHOULD then publish an `open` revision
without the `claim` tag.

### Proposing a solution

1. A participant publishes a `1419` event. This does not change the problem's
   status, but clients SHOULD show that a solution is waiting for review.
2. The creator or a maintainer SHOULD publish a revision with `status` `patched`
   and a `patch` tag naming the solution.
3. To accept it, they publish a `closed` revision that keeps the `patch` tag of
   the accepted solution. To reject it, they publish an `open` revision without
   that tag.

An author withdraws a solution with a NIP-09 deletion request, and replaces it
by publishing a new `1419` event.

### Discovery

* Claims and solutions for one problem:
  `{"kinds": [1418, 1419], "#a": ["<origin coordinate>"]}`.
* Every claim that can still be in effect:
  `{"kinds": [1418], "since": <now - 86400>}`.
* Deletion requests for claims and solutions: `{"kinds": [5], "#e": ["<event ID>", …]}`.



## Discussion
Discussion is a separate thing: it uses `kind 1111` comments
([NIP-22](https://github.com/nostr-protocol/nips/blob/master/22.md)), either on
the problem or on a claim or solution event.


## Implementation guidance

### Identity, revisions and replacement

`d` identifies a problem **inside its creator's namespace**. Events published by maintainers using the same `d` are replacements if they are
newer. 

This is a client-side replaceable event rather than a relay-side one: clients are expected to use the most recent event with the same d-tag, if its author is the creator or a maintainer (see *Maintainers*).

Therefore:

> **Clients MUST group revisions by origin coordinate**, never by
> `(event.pubkey, d)`. Grouping by `(event.pubkey, d)` renders the same problem
> once per key that ever touched it, with contradictory statuses, and inflates
> every count in the UI.

* `origin` is the coordinate of the original `31971` event and never changes.
* `previous` names the immediately preceding revision. If only one prior
  revision exists, both tags carry the same event ID.
* The current revision is the newest event for the coordinate that no other
  event names as `previous`, published by the creator or a maintainer.
* `genesis` is the event ID of that original event. It is included for auditing and disambiguation, and it may no longer be on relays.

### Event references rot; coordinates do not

Relays drop replaced revisions, so **event ID references to other problems
break over time while coordinate references do not**. A client that follows
parent event IDs loses the entire subtree below a revised problem; a client that
follows parent coordinates loses nothing.

Consequences:

* Clients MUST treat a missing `genesis` or `previous` target as
  normal, not as an error, and MUST NOT use an unresolvable event ID to decide
  whether a problem exists.
* Clients SHOULD resolve a parent through its `a` coordinate, and SHOULD fetch
  parents by coordinate (`#d` + `authors`), not by ID.
* A client MUST NOT conclude that a problem is a root just because its parent
  event ID cannot be fetched. Omission of the parent `a` tag is the only
  reliable root signal.

## Parent links

A parent edge is an `a` tag that points at another `31971` coordinate and is
**not** the `origin` self-tag. 

| Spelling |
|---|
| `["a", "31971:<pubkey>:<d>", "<relay hint>"]` - slot 2 is a relay hint |
| `["a", "31971:<pubkey>:<d>", "parent"]` — slot 2 is the literal marker `parent` |

Because slot 2 is a relay hint in the dominant spelling and a marker in the
legacy spelling, a client MUST ignore slot 2 values that are neither a URL nor
a recognised local hint, and MUST treat any non-`origin` `a` tag pointing at a
`31971` coordinate as a parent.

* Multiple parent tags are permitted (a DAG, not a tree).
* Clients MUST walk the graph with a visited set: nothing prevents cycles on
  the wire even though the protocol assumes a DAG.
* `e` tags MUST NOT be used to construct the graph. It is
  informational, it is stale by design, and it MAY be omitted by publishers.

## Root scope

A tree root is a problem that omits the parent `a` tag and sets `A` to its own
coordinate. Every other problem in the tree carries:

* `A` — the root's coordinate;

Discovery:

* To fetch one tree, subscribe to `{"kinds": [31971], "#A": ["<root coordinate>"]}`.
* To browse every published tree, page over `{"kinds": [31971]}` and group by
  the `A` tag; roots are the events where `A` equals their own origin coordinate.
* A problem with no `A` tag belongs to no known tree. Clients SHOULD NOT drop it:
  it is still a valid problem with a valid coordinate.

## Maintainers

Maintainers are the pubkeys permitted to replace a problem and to move its
status. A client resolves the maintainer list in this order:

1. `["p", "<pubkey>", "<relay hint>", "maintainer"]` tags on the event — the
   dominant spelling;
2. otherwise the parent problem's list, then the tagged Rocket, and any tagged repositories.

The origin coordinate's creator is always permitted to replace their own
problem. Clients SHOULD copy the parent's maintainer list into a new child.

## Lifecycle

| Status | Meaning | Valid next states |
|---|---|---|
| `draft` | A draft that the author is not happy with yet, usually hidden from other users in the client. | `open`, `closed`, `rfm` |
| `rfm` | *Request For Maintainers*: the problem is not yet actionable and needs more guidance from maintainers | `open`, `closed` |
| `open` | Actionable and unclaimed.  | `children`, `claimed`, `patched`, `closed`, `rfm` |
| `children` | Too big to solve directly; has open children. | `open`, `closed` (only once all children are closed) |
| `big` | Too big to solve directly and needs children to be defined. | `children` |
| `claimed` | Claimed by a participant who is expected to produce a solution within 24 hours. | `open`, `patched`, `closed` |
| `patched` | A solution exists but has not yet been validated in production | `open`, `claimed`, `closed`, `rfm` |
| `closed` | The problem no longer exists or is no longer relevant. | `open` (re-opening) |

New problems MUST set `status`. It SHOULD be `open`, unless the parent's `child_status` is `rfm` or the author is publishing a `draft`.

* Clients MUST treat a missing or unrecognised `status` as `rfm`, because nobody has confirmed that the problem is actionable.
* Clients SHOULD render `rfm` as *Request For Maintainers*.
