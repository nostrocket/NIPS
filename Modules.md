# NIP-1969: Solution Modules
##### NIP1962 STATUS: RAW; Version: 00

Kind `31969`

A **module** is a named, durable candidate answer to **one problem** in a problem tree
([NIP-1971](Problems.md)). It says *who has an answer, what the answer is, and how far along it
is* — the thing a problem's `status` cannot express.

A module belongs to a **Rocket** (a `kind 31108` SEC, [MSBR334000](MSBR334000.md)) and,
when one exists, to the **parent Rover** ([MSBR334001](MSBR334001.md)) whose scope contains it.

A module is not an economy. It has no `ignition`, no MSB chain, no `ruleset`, no merits, no
votepower and no sats. It is a component of a project, not a project.

## Three rungs, one ladder

The problem tree says what is unsolved. Three things can be attached to it, and they differ in
how much of an institution they are:

| Rung | What it is | Ceremony | Belongs to |
|---|---|---|---|
| `kind 1` reply tagging the problem coordinate | a moment: a claim, a link, a progress note | none | nothing |
| **module** (`kind 31969`) | a named, durable candidate answer with a state and a scope | one event, revisable | a Rocket, optionally a Rover |
| **rover** (`kind 31108` + `carrier`) | an SEC in full: contributors, treasury, merits, votepower, products | ignition, state chain, votes | its carrier |

These are rungs, not a taxonomy: **a module graduates into a rover** (*Graduation to a Rover*)
when it acquires an economy. Nothing has to decide at authoring time which one it "is".

## Tags

| RFC 2119 | Description | Spec or Example |
|---|---|---|
| MUST | Identifier. 64 lowercase hex characters, generated at random. Never derived from the title. Minted once and never regenerated. | `["d", "<64 hex>"]` |
| MUST | One sentence naming the proposed answer. ≤ 140 characters. | `["title", "<up to 140 characters>"]` |
| SHOULD | One paragraph: what this module does about the problem. ≤ 560 characters. | `["para", "<up to 560 characters>"]` |
| OPTIONAL | One page, MAY include markdown: the approach, its limits, what it does *not* cover. | `["page", "<extended description>"]` |
| OPTIONAL | Free-form description. | `.content` |
| MUST | Self reference, with the marker `origin`. | `["a", "31969:<pubkey>:<d>", "", "origin"]` |
| MUST | The problem this module answers, with the marker `problem`. MAY be repeated. | `["a", "31971:<pubkey>:<d>", "<relay hint>", "problem"]` |
| MUST* | The Rocket this module belongs to. The fourth element MAY be the marker `rocket` or absent. MAY be repeated. | `["a", "31108:<pubkey>:<d>", "<relay hint>"]` |
| SHOULD | The parent Rover, with the marker `rover`. MAY be repeated. | `["a", "31108:<pubkey>:<d>", "<relay hint>", "rover"]` |
| MUST | Lifecycle status, see *Status*. | `["status", "<proposed \| building \| partial \| review \| shipped \| abandoned>"]` |
| OPTIONAL | Descriptive completion estimate for this module's own documented work, a whole number 0–100. At most one tag. | `["progress", "50"]` |
| SHOULD | A maintainer pubkey: who is answerable for this module. One tag per maintainer. | `["p", "<pubkey>", "<relay hint>", "maintainer"]` |
| SHOULD | Where the work actually lives. | `["repo", "30617:<pubkey>:<d>", "<relay hint>"]` |
| OPTIONAL | Event ID of the **genesis** (first) revision of *this* coordinate. | `["e", "<genesis event ID>", "<relay hint>", "genesis", "<author>"]` |
| OPTIONAL | Event ID of the revision this event replaces. | `["e", "<previous event ID>", "<relay hint>", "previous", "<author>"]` |
| OPTIONAL | Current Bitcoin block when this event was published. | `["bitcoin", "<height>:<hash>"]` |
| OPTIONAL | A topic. | `["t", "<topic>"]` |
| MUST NOT | Anything that makes this an MSB or an economy: `ruleset`, `ignition`, `parent`, `mission`, `merit`, `sats`, `address`, `product`, `amr_sale`, `proof_id`, `proof_full`, `proof_raw`, `crossfunding` | — |

\* MUST when the problem's tree is rooted by a Rocket; MUST be omitted when it is not (see
*Scope: which rocket, which rover*). A module MUST carry at least one `problem` tag. A module MUST NOT carry a `rocket`
tag without one: a thing that belongs to a Rocket but answers no problem is a product
([`kind 1908`](Products.md)) or a rover, not a module.

A module does **not** carry the root-scope tags `A`, `E`, `K` and `P` that a problem carries.
The problem link *is* the scope; duplicating the root on the module would be a second place for
it to be wrong.

### The rocket link is the unmarked `a` tag

On kinds other than `31108`, an `a` tag naming a `31108` coordinate already means "the SEC this
event belongs to" — see [Products.md](Products.md) and [Merits.md](Merits.md). A module follows
that spelling: **an `a` tag naming a `31108` coordinate with no marker, or with the marker
`rocket`, is a rocket link.** Clients MUST accept both spellings and MUST NOT require the
marker.

The `rover` link needs a marker only because a second `31108` coordinate would otherwise be
ambiguous. Clients MUST treat a `31108` `a` tag whose fourth element is the literal `rover` as a
rover link, and every other `31108` `a` tag as a rocket link.

The marker is in slot 3, not in the tag name, because multi-character tag names are not indexed
by khatru-based relays and therefore cannot be queried; `#a` is indexed, and it is already the
spelling this specification family uses for "the SEC this belongs to" (see
[MSBR334001](MSBR334001.md), *Non-normative: why the link is not `parent`*).

## Identity and revisions

A module's identity is its coordinate, `31969:<pubkey>:<d>`, and it never changes. A revision
keeps the same `pubkey` and `d` and records lineage with `genesis` and `previous` markers
carrying the author of the referenced revision in the last slot, exactly as a problem does
([Problems.md](Problems.md), *Identity, revisions and replacement*).

* Clients MUST group revisions by the origin coordinate, never by `(event.pubkey, d)`.
* Clients MUST treat a missing `e`/`genesis`/`previous` target as normal, not as an error, and
  MUST NOT use an unresolvable event ID to decide whether a module exists.
* The current revision is the newest event for the coordinate that no other event names as
  `previous`.
* A module MAY be replaced by a key other than its creator's, and the origin coordinate keeps
  the *creator's* pubkey. The same maintainer rules as [Problems.md](Problems.md) apply.

## Scope: which rocket, which rover

Two links point up, and both are **derived** from the third. The derivation is authority; the
declared tags are a verified index, carried so that one query can answer "what is built for this
Rocket" without walking the problem tree. This is the same move `31971` already makes with
`A`, `E`, `K` and `P`: all derivable, all carried, all for queryability.

### The tree's rocket

The Rocket of a problem tree is:

1. the `31108` coordinate named by an unmarked `a` tag on the tree's **root** problem
   ([Problems.md](Problems.md), *A Rocket this problem applies to*); or, failing that,
2. the Rocket whose `problem` tag names the root problem's coordinate
   ([MSBR334000](MSBR334000.md), *Problem Statement*); or
3. none — a problem tree MAY exist without a Rocket.

Both spellings are checked because they are two ends of one claim, and only one of them is live
in the Routstr tree today: the root problem carries no `31108` `a` tag at all, while the Routstr
Rocket's head carries
`["problem","31971:4bf150c3…:6181e565…","wss://relay.routstr.com"]`. So **deriving a tree's
Rocket requires reading `kind 31108` heads, not only problems** — a client that reads problems
alone cannot verify any rocket link, and MUST render those links as detached (*Scope or
narrative*).

A module MUST name the Rocket when the tree has one, and MUST omit the tag when it does not. A
module whose tree has no Rocket is valid and is rendered under the problem alone, marked
**scope-less**.

### The parent rover

A module's **parent rover** is the *nearest* rover that claims the module's problem or one of
its ancestors: walking up from the module's problem toward the root, the first problem that any
rover names in its `problem` tag. "Reaches" means **ancestor-or-self**, so a rover ignited for
*Routing* is the parent rover of a module for *Cache-aware ranking*.

A rover reaches a problem if its `problem` tag names that problem's coordinate. A module MAY name
several rovers; the derivation yields at most one, and the declared tags are what a client reads
when it wants the others.

A module with no parent rover is normal, and is the normal case today: **no rover has been
ignited in the wild.** The tag is `SHOULD`, not `MUST`, precisely so that modules are usable
before the first rover exists.

### Scope or narrative

For each declared `rocket` and `rover` link, a client resolves the problem chain (with a visited
set — nothing prevents a cycle on the wire) and compares:

| The declared link | A client |
|---|---|
| agrees with the derivation | MUST render it as **scope**: the module nests under that Rocket or Rover |
| resolves, but the derivation disagrees | MUST still display the module, and MUST render that link as **narrative**, marked **unverified**; MUST NOT nest by it |
| does not resolve at all | MUST still display the module, marked **detached**; MUST NOT drop it |
| the problem itself does not resolve | MUST still display the module under its declared Rocket, marked **orphaned** |

This mirrors [MSBR334001](MSBR334001.md): a rover whose carrier is missing is displayed, not
hidden, and a rover whose problem is not in its carrier's tree is narrative rather than scope.
An unverified `rover` link is still information — it says *this team is building it*, even when
the problem sits outside that rover's scope.

A client MUST NOT let a declared link move a module in the UI against the derivation, and MUST
NOT treat the absence of a rover link as evidence that no rover exists.

## Status

| Status | Meaning | Valid next states |
|---|---|---|
| `proposed` | An approach is described. Nobody has committed to building it. | `building`, `abandoned` |
| `building` | Work is underway. | `partial`, `review`, `shipped`, `abandoned` |
| `partial` | Part of the problem's scope is covered and usable; the rest is not. | `building`, `review`, `shipped`, `abandoned` |
| `review` | The author believes the work is complete; it awaits review, merge or adoption. | `building`, `shipped`, `abandoned` |
| `shipped` | Merged, or in use by someone other than its author. | `building` (reopened), `abandoned` |
| `abandoned` | No longer pursued. Kept and rendered, never deleted. | `proposed`, `building` |

* Clients MUST treat a missing or unrecognised `status` as `proposed`, because that claims the
  least.
* This enum is **deliberately distinct** from the problem lifecycle (`draft`/`rfm`/`open`/
  `claimed`/`patched`/`closed`). One `status` vocabulary across two kinds makes every `status`
  query ambiguous, and the two lifecycles are not the same: a problem is `closed` when it is
  *solved*, a module is `shipped` when *this answer* exists. They coincide only by accident.
* `abandoned` is a state, not a deletion. A module that is gone leaves a hole in the record of
  what was tried, and the record of what was tried is most of the value.

### Evidence

A module SHOULD carry a `repo` coordinate, or a `kind 1` note referencing the module coordinate,
before it claims `shipped`. A client SHOULD render a `shipped` module with neither as
**unevidenced** — but MUST NOT treat it as invalid. Permissionless means anyone may claim; it
does not mean the claim is worth the same as a merged pull request, and saying so is a rendering
decision, not a validity rule.

## Multiplicity

There may be any number of modules for one problem, and they may compete. This is the point: the
problem's `patched` status is one boolean with nothing behind it, while three modules say *which*
three answers exist, by whom, and how far along each is.

* Clients MUST NOT collapse a problem's modules into one, or pick a winner without saying so.
* Clients MUST NOT rank problems by their number of modules. Five `proposed` modules and no
  `shipped` one is an unsolved problem with five ideas, not a solved one.
* A module MAY answer more than one problem (one code change, three problems). Clients MUST walk
  the problem links with a visited set, exactly as they walk parent links.

## What a module MUST NOT carry

A module is a *component of a project*. The following are how it stops being one:

* **No `ruleset`, `ignition` or `parent`.** A module is not an MSB and MUST NOT declare one.
  If it did, it would inherit MSBR334000's `>80%` votepower rule for state changes — and a module
  with no merits has *zero* votepower, so it could never be revised. It would be permanently
  frozen at whatever it first said.
* **No merits, votepower, sats, addresses, products or AMR sales.** Those are what a rover is
  for. A module that acquires them has graduated (*Graduation to a Rover*), and should say so by
  igniting one.
* **No changelog.** A module is a state, not a stream. Progress notes are `kind 1` replies
  tagging the module coordinate; the module event holds the current state in full, the way a
  `31108` does for a Rocket.

## Completion estimate

A module MAY carry one `progress` tag with a canonical integer string from `0` through `100`.
It estimates completion of the module's own documented work, not the proportion of its linked
problem covered. It confers no authority, governance weight or economic entitlement and MUST
NOT be used as a ranking signal. Scope and remaining work belong in prose.

Partial updates preserve this tag when progress is omitted; an explicit value replaces the
existing value rather than appending another. Missing progress is unknown, not zero.

## Discovery

```jsonc
// every module answering one problem
{"kinds": [31969], "#a": ["31971:<problem pubkey>:<problem d>"]}

// every module in one Rocket  — the project dashboard, in one query
{"kinds": [31969], "#a": ["31108:<rocket pubkey>:<rocket d>"]}

// every module in one Rover
{"kinds": [31969], "#a": ["31108:<rover pubkey>:<rover d>"]}

// everything, grouped by origin coordinate
{"kinds": [31969]}
```

`#a` matches the whole coordinate string in slot 1, so a Rocket query returns a module that names
both a Rocket and a Rover — which is why the Rocket tag is `MUST` and the Rover tag is not.

Count **coordinates, not events**: a relay may serve several revisions of one module at once.
Take the newest per origin coordinate.

Coordinates never rot. A Rocket keeps its `pubkey` and `d` for life, so a module's Rocket link
survives every revision of the Rocket's state without being touched, and a module's problem link
survives every revision of the problem. This is why both links are coordinates and neither is an
event ID.

## Client behaviour

| RFC 2119 | A client |
|---|---|
| MUST | render a problem's modules under that problem, each with its status |
| MUST | render a Rocket's modules, grouped by Rover and then by problem |
| MUST | derive the Rocket and the parent Rover from the problem chain before trusting a declared link |
| MUST | display a module whose declared link is unverified, detached or orphaned, marked as such |
| MUST | group revisions by origin coordinate and take the newest |
| MUST | treat a missing or unrecognised status as `proposed` |
| MUST NOT | nest a module by a link the derivation disagrees with |
| MUST NOT | treat a problem with no modules as unsolved, or a problem with a `shipped` module as solved |
| MUST NOT | count modules as a progress or quality metric |
| MUST NOT | treat a module as an MSB, an economy, or a vote |
| SHOULD | show `unevidenced` on a `shipped` module with no `repo` and no referencing note |

## Graduation to a Rover

A module becomes a rover when it acquires an economy: contributors who should hold equity, a
treasury, products to sell, sats to distribute. The module itself does not change kind. Instead
its participants ignite a rover ([MSBR334001](MSBR334001.md)) whose `carrier` is the module's
Rocket, whose `problem` is the module's problem, and whose `mission` is the module's title
sharpened to under 140 characters:

```json
["ruleset", "334000"]
["ruleset", "334001"]
["ignition", "this"]
["parent", "this"]
["a", "31108:<module's rocket pubkey>:<module's rocket d>", "<relay hint>", "carrier"]
["problem", "31971:<module's problem pubkey>:<module's problem d>", "<relay hint>"]
["mission", "<the module's title, sharpened to <140 characters>"]
```

and SHOULD record where it came from, so the rover has provenance:

`[ "a", "31969:<module pubkey>:<module d>", "<relay hint>", "module" ]`

`MSBR334001` does not define that marker. A client that does not know it MUST ignore it, and
until it is defined in a ruleset it is a convention, not a requirement. After graduation the
module SHOULD be revised to add the `rover` link and to keep its status honest — a rover existing
is not the same as a module shipping.

## Relationship to the problem's status — one direction only

Modules inform a problem's status. They never set it.

| If | Then |
|---|---|
| some module is `building` | a maintainer SHOULD consider the problem `claimed` |
| some module is `partial` or `review` | a maintainer SHOULD consider the problem `patched` |
| some module is `shipped` and reviewed | a maintainer MAY move the problem to `closed` |
| every module is `abandoned` | the problem is still `open`; nothing about it changed |
| no module exists | nothing is known about who is working on it |

A client MUST NOT derive `closed` from a module's existence. Closing a problem is a maintainer's
act on the problem, signed by them, because it is a claim about the world and not about one
answer to it.

The converse is forbidden in the other direction too: a module MUST NOT take its `status` from
the problem. A problem may be `open` while a module is `shipped` and unadopted — that is a
perfectly ordinary and interesting state, and it is invisible today.

Deriving in both directions would make two hand-edited sources of truth out of one fact, which is
the failure this tree already has a problem about (*Sources of truth are a hand-edit*, `735a6aa1`).

---

## Non-normative: why `31969`, and why not `3110x`

**Why not `3110x`.** In this family, "belongs to a Rocket" is a **tag** relationship, never a
number relationship. Merits are `1409`–`1413` and products are `1908`; both are linked to a
`31108` coordinate by an `a` tag and neither is numbered near `31108`. The only thing at `3110x`
is the state event itself — and a rover is also `31108` because a rover *is* a Rocket in full,
the same object with a declared link upward.

A module is not that, and a neighbouring number would assert a membership it does not have:

* An MSB client ranging over `31xxx` would pick it up, find no `ignition` and no `ruleset`, and
  render a broken SEC. [Problems.md](Problems.md), *Kind reuse*, is a whole section about what
  adjacent-number guessing costs.
* Adjacent numbering makes `["ruleset", "334002"]` feel natural, and then it *is* an MSB and
  inherits the votepower amendment rule that would freeze it at zero merits.

**Why `31969`.** This specification family picks kind numbers for their historical meaning (see
[numerology.md](numerology.md)): `31108` is the date on the Bitcoin whitepaper, `1971` is the end
of the gold window, `1908` is the Model T. `1969` is Apollo 11 — and the Lunar Module *Eagle* is
the thing that flew a rocket's component to where the work actually happened. `NIP-1969` →
kind `31969` follows the same `+30000` convention as `NIP-1971` → `31971`.

**Why not a `kind 1` reply.** A reply has no identity, no revisions and no state: it is a moment.
It cannot answer "what is the current state of the answer to *Routing*" because there is nothing
to be current. The three rungs in *Three rungs, one ladder* exist so that each question gets the
cheapest object that can answer it.

---

>#### Case Study: Routstr
>**Rocket:** `31108:4bf150c3df7c821233a3525e2039cebaafa63504f4644304fc507a2cf0f121dd:Routstr`
>**Parent rover:** none ignited yet
>**Problem:** *Cache-aware ranking*, a child of *Routing* —
>`31971:4bf150c3df7c821233a3525e2039cebaafa63504f4644304fc507a2cf0f121dd:5e5d5efd7cd330e0f8a906fef2c4e8720f6445688835dc1e8313a6a7fed770c4`
>
>A module mounted against *Cache-aware ranking*, showing the whole tag set:
>
>```json
>{
>  "kind": 31969,
>  "tags": [
>    ["d", "7c0f2a41b9d3e80651a4c2f7e91b3d05c8a6f2e47019d3b8c5e6a1f042d7b9c3"],
>    ["title", "Cost function over measured cache hit rate, with sample count and age"],
>    ["para", "Replace the single output-rate comparison with a cost computed from the four rates a route publishes and the cache hit rate the client has actually measured for it. Unmeasured routes read as unknown, not as free."],
>    ["a", "31969:4bf150c3df7c821233a3525e2039cebaafa63504f4644304fc507a2cf0f121dd:7c0f2a41b9d3e80651a4c2f7e91b3d05c8a6f2e47019d3b8c5e6a1f042d7b9c3", "", "origin"],
>    ["a", "31971:4bf150c3df7c821233a3525e2039cebaafa63504f4644304fc507a2cf0f121dd:986b3b220ebfa61e79e21d2ebfa68ba1a34fc9a579703c1cf050c2c9c43c1971", "wss://relay.routstr.com", "problem"],
>    ["a", "31108:4bf150c3df7c821233a3525e2039cebaafa63504f4644304fc507a2cf0f121dd:Routstr", "wss://relay.routstr.com"],
>    ["status", "partial"],
>    ["repo", "30617:<pubkey>:routstr-sdk", "wss://relay.routstr.com"],
>    ["p", "<maintainer pubkey>", "wss://relay.routstr.com", "maintainer"]
>  ],
>  "content": "### What it does\n\nThe SDK's `estimateMinCost` reads one field. This replaces it with…\n\n### What it does not cover\n\nNothing measures time-to-first-token yet, so the speed axis is still absent — that is the *Cache-aware ranking* problem's sibling, not this module's scope."
>}
>```
>
>The module answers *Cache-aware ranking*, belongs to the Routstr Rocket, and derives no parent
>rover because none exists. Its problem sits inside the Routstr tree, so the Rocket link is
>verified scope — by *The tree's rocket* path 2, since the Rocket's head names the root problem in
>its `problem` tag and the root itself names no Rocket.
>One query returns it for the whole project —
>`{"kinds":[31969],"#a":["31108:4bf150c3…:Routstr"]}` — and another returns it under the problem
>it answers, `{"kinds":[31969],"#a":["31971:4bf150c3…:986b3b22…"]}`. Neither walks the tree.
>
>Note what is *not* in the event: no `ruleset`, no `merit`, no claim about how much of the problem
>it covers, no changelog. (`progress`, when present, estimates the module's own work; this event
>states no figure, so its completion is unknown rather than zero.) The status is `partial` because
>the cost function exists and the speed axis does not — and the prose says so, in a place a human
>reads and a ranker does not.

## Open questions

* **Rover provenance marker.** `["a", …, "module"]` on a rover's `ignition` is proposed in
  *Graduation to a Rover* and is not defined by any ruleset. It needs a `MSBR334002` clause or a
  `334001` revision, or it stays a convention that clients ignore.
* **Rocket-of-a-tree, two spellings.** *The tree's rocket* allows either the root problem's
  `31108` `a` tag or a Rocket's `problem` tag, and prefers the problem's own tag when both are
  present and disagree.
  In the Routstr tree only the second exists: the root problem (`6181e565…`) carries no `31108`
  tag, and the Rocket's head names the root in its `problem` tag. Two consequences worth naming.
  A client MUST read `kind 31108` heads to verify rocket scope at all. And a *second* Rocket may
  legitimately name the same root problem — that is a fork, not an error — so a client SHOULD
  render a problem reachable from more than one Rocket under each of them rather than picking
  one. The cleaner fix is for the root problem to carry its own `31108` `a` tag, which is a
  problem for the tree, not for this document.
* **Multi-problem modules and duplication.** One module answering three problems is allowed and
  will make "how many modules does this problem have" ambiguous to read. Whether clients should
  show a shared module once per problem or once overall is unresolved.
