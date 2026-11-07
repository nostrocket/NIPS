# Editors and maintainers — implementer handoff

**Status:** specification only. The rules are written into `MSBR334000.md`,
`Problems.md`, `MSBR334001.md` and `Merits.md`; no client implements them yet,
including the `appleproblems` tool. Nothing has been published to a relay.

## In plain terms

- A project can pick a small group of trusted people who may edit anything in
  its problem list.
- If that list exists, it replaces the old rules: a problem's own caretakers
  are ignored, and even the person who wrote the problem cannot edit it unless
  they are on the list.
- Anyone can still add a brand new problem. The list gates changes, not
  existence.
- When an editor edits someone else's problem, the original author stays
  attached to it and the old version is kept as history. That is how several
  editors work on one problem instead of each making a copy.
- Two things stay out of reach: the project's own state record, and the
  top-level problem that states what the project is about.
- A sub-project has its own list. Its parent's list does not reach into it.
- There is no voting. The list is changed by the one key that publishes the
  project's state record.
- You cannot delete someone else's edit: the network only honours a deletion
  from the key that made it. You can only overwrite it.

## The two models at a glance

| | Maintainers (pre-existing) | Editors (new) |
|---|---|---|
| Where declared | on each `31971` / `31969` event | on the Rocket's `31108` head |
| Tag | `["p", <pubkey>, <hint>, "maintainer"]` | `["p", <pubkey>, <hint>, "editor"]` |
| Scope | that one item, inherited from its parent if absent | every problem and module in the Rocket's tree |
| Creator's inherent right | yes, always | **no** — suspended while a list exists |
| Changed by | republishing the item | republishing the Rocket head (one key, no vote) |

They are not two mechanisms that compete. Where an editor list is present it
replaces the maintainer resolution entirely.

## Vocabulary

- **Coordinate** — `31971:<pubkey>:<d>`. `d` is stable forever; a revision
  keeps the same `d`.
- **Origin coordinate** — the coordinate of the *creator*, carried on every
  revision as `["a","31971:<creator>:<d>","","origin"]`. The marker may appear
  in slot 2 or slot 3; check both.
- **Tree** — problems sharing the same `A` tag (the root's coordinate). The
  root is the event with no parent `a` tag; for a root, `A` equals its own
  origin coordinate.
- **The tree's Rocket** — resolved in this order (`Modules.md`, *The tree's
  rocket*): (1) an unmarked `a` tag on the **root** naming a `31108`
  coordinate; (2) otherwise the Rocket whose `problem` tag names the root's
  coordinate; (3) otherwise none. In Routstr today only (2) is live: the root
  problem carries no `31108` `a` tag, and the Rocket head carries
  `["problem","31971:4bf150c3…:6181e565…", …]`.
- **State publisher** — the key that signs the Rocket's `31108`. NIP-31108
  requires every revision's `parent` to come from the same pubkey, so for a
  given coordinate this is fixed at ignition. That is why the editor list
  needs no vote: only that one key can change it.

## Wire format

On the Rocket head (`kind 31108`), one tag per editor:

```
["p", "<editor pubkey>", "<relay hint>", "editor"]
```

For the Routstr rocket:

```
31108:4bf150c3df7c821233a3525e2039cebaafa63504f4644304fc507a2cf0f121dd:Routstr

["p", "aaaa…aaaa", "wss://relay.routstr.com", "editor"]
["p", "bbbb…bbbb", "wss://relay.routstr.com", "editor"]
```

No `editor` tag means no list, and the tree is governed by NIP-1971's ordinary
maintainer rules — deployed trees are unaffected. The list is read from the
**current head** and may gain or lose a key with any revision.

An editor's revision of a problem looks like any NIP-1971 cross-author
replacement:

```
["d", "<same d>"]
["a", "31971:<creator>:<d>", "", "origin"]           ← still the CREATOR, never the editor
["a", "31971:<parent pubkey>:<parent d>", "<hint>"]  ← parent edge, coordinate
["A", "31971:4bf150c3…:6181e565…"]                   ← tree root, unchanged
["e", "<genesis event id>", "", "genesis", "<genesis author>"]
["e", "<previous event id>", "", "previous", "<previous author>"]
["status", "…"]  ["title", "…"]  …
```

The event's own signature is the **editor**. The coordinate is the
**creator's**.

## Algorithm

### Write path — who may publish

Given a head event and a signer:

1. Resolve the tree's Rocket from the root (see *Vocabulary*).
2. If that Rocket's head has no `editor` tag → ordinary NIP-1971: allowed if
   `signer == origin creator` **or** the signer is in the resolved maintainer
   list.
3. If it has an editor list:
   - **genesis** (the first event of a coordinate) → **always allowed**,
     whatever key signs it. Creation stays permissionless; the list gates
     changes, not existence. Without this, declaring a list would
     retroactively erase every problem whose creator is not on it.
   - **revision** → allowed **only** if the signer is in the list. The
     creator's inherent right and the per-item `maintainer` tags are both
     ignored.

### Read path — which revision is the head

For a coordinate, candidates = **the genesis event** ∪ **revisions signed by a
key on the Rocket's current head**. The head is the newest candidate; the event
id breaks ties. A newer revision by a non-editor must **not** be rendered as
the coordinate's state in this tree.

The excluded events remain valid Nostr events. Other trees, and clients that do
not implement the ruleset, will read them normally. "Excluded" means *not this
Rocket's view*, never *invalid*.

## Case table

| Situation | Result |
|---|---|
| Rocket declares no editor list | unchanged; creator + maintainers |
| Non-editor creates a new problem | allowed — it renders in the tree as a new problem |
| Non-editor revises an existing problem | ignored for head selection; still a valid event elsewhere |
| Creator revises their own problem, creator is **not** an editor | ignored — inherent right is suspended |
| Two editors revise concurrently | both valid; newest `created_at` wins, event id breaks ties |
| Editor removed from the list | their revisions stop being candidates; the coordinate falls back to the newest remaining-editor revision, else genesis |
| Root problem revised | **not** governed by the list — it is the SEC's problem statement, altered by the state publisher |
| Rocket `31108` revised | **not** governed by the list — a state revision, same pubkey, NIP-31108 |
| Rover's tree | **not** governed by its carrier's list — the rover's own head decides |
| Problem with no `A` tag / no Rocket | unchanged; ordinary maintainers |

## Deliberate exclusions

1. **The `31108` head itself.** Adding or removing an editor *is* a head
   revision, so it cannot be gated by the list without circularity. NIP-31108
   already fixes the publisher.
2. **The root problem, where it is the Rocket's problem statement.** Otherwise
   an editor could rewrite the Rocket's stated problem without the Rocket's own
   authority. No-op in Routstr today: root creator and state publisher are both
   `4bf150c3…`.
3. **Rover trees.** A rover is a separate MSB with its own head; carrier
   authority would break MSBR334001's permissionless composition. A rover that
   wants the same editors names them in its own head.

Out of reach by protocol rather than by choice: **deletion**. A NIP-09 kind-5
is honoured only from the event's own author, so an editor cannot delete
another key's revision of a problem. A rogue editor's revision can only be
superseded by a later editor revision, never removed.

## Worked example

Rocket `Routstr`, editors = {A, B, C, D}. Alice (not an editor) creates a
problem:

```
t0  Alice  d=x  genesis   ← candidate (creation is open)
t1  Bob    d=x  revision  ← editor; origin still 31971:alice:x
t2  Carol  d=x  revision  ← editor; previous = Bob's event
t3  Dave   d=x  revision  ← not an editor: ignored by this tree
```

The tree shows Carol's version. Dave's event is on the relays, valid, and
visible to anyone reading `kind 31971` without the ruleset. Now Alice revises at
`t4` — also ignored, because her creator right is suspended. Remove Bob from the
list: candidates become {genesis, Carol's revision} (Bob's drop out); Carol's
version is still head. Remove Carol too: the coordinate falls back to Alice's
genesis, and the problem stays in the tree with its original text.

## Where the specification lives

- `MSBR334000.md` → **`### Editors: who may change this SEC's problems and
  modules`** — the normative section. Also `### Ruleset Updates` (no threshold;
  defines *state publisher*) and `### Votepower (retired)` (nothing here is
  decided by a tally).
- `Problems.md` → **`### Maintainers`**, the paragraph *"A Rocket's editor list
  overrides all of the above."* Also the head-selection bullet under *Identity,
  revisions and replacement*, and the changelog entry.
- `MSBR334001.md` → **`### A carrier's editor list does not reach a rover's
  tree`**, plus the *Merits and Sats* bullets.
- `Modules.md` → unchanged on purpose; it already says "the same maintainer
  rules as Problems.md apply", so the override flows through.
- `Merits.md` → status note: approval is the state publisher recording the lot,
  not a tally.

## What the code does today, and what must change

The tool fails closed on authority but knows nothing about editors. Three
edits:

**`problems.ts`**

- `ROOT` is hardcoded to the Routstr tree. `loadProblems` fetches
  `{kinds:[31971], "#A":[ROOT]}` — it never loads a `31108`, so the editor list
  is invisible to it.
- `parseProblems` dedupes by origin coordinate and takes the newest event,
  **with no author filter**. This is where the read-side rule goes.
- Needs: a loader for the Rocket head (`{kinds:[31108], authors:[4bf150c3…],
  "#d":["Routstr"]}`), the editor set extracted from it, and an editor-aware
  head selection. Note `relay.redsh1ft.com` ignores `#d` on `31108` and returns
  other rockets — re-check the `d` tag client-side.

**`render.ts`**

- `findHead` sorts by `created_at` desc, then id — no lineage check, no author
  filter. It must skip non-editor revisions when the tree has a list, or `edit`
  will draft against an invisible head.
- `resolvedMaintainers` walks parents and returns `[]` (deny) when nothing
  resolves. Add the editor short-circuit ahead of it.
- `assertRevisionAllowed` allows creator-or-maintainer. It must consult the
  editor list **first**, and must still allow genesis.
- `maintainersOf` / `commonTags` write `["p", …, "maintainer"]` into new
  problems and revisions. Under an editor list those tags are ignored; the spec
  says clients may keep writing them for pre-editor clients. Decide and
  document.
- The parent-move check consults the **new parent's** maintainers. Under an
  editor list that is the wrong question — a move can cross into a different
  tree with different editors. See open question 2.

**Call sites of `findHead`** — `edit-problem.ts`, `publish-draft.ts`,
`publish-plan.ts` — all inherit whatever `findHead` decides, so fixing it once
covers drafts and publish readback.

`show-problem.ts` prints maintainers; it should print the editor list and
whether it is in force, or an operator cannot tell why a revision was refused.

## Open questions

1. **Removal re-writes history.** Reading the list from the *current* head means
   removing an editor hides their earlier revisions. That is arguably correct
   ("the Rocket views only these keys") and it is what the spec says, but it is
   the sharpest consequence. Time-based grandfathering is explicitly forbidden —
   `created_at` is client-claimed and unauthenticated. If stable history is
   needed, the only sound lever is a Bitcoin height carried on the Rocket head,
   which would be a new spec decision.
2. **Moving a problem between trees.** `edit --parent` can move a problem under
   a different root, therefore under a different editor list. Who authorizes the
   move: the source tree's editors, the destination's, or both? Unspecified; the
   tool currently checks the new parent's maintainers. Recommendation: require
   both.
3. **Ambiguous Rocket ownership.** `Modules.md` resolves the tree's Rocket by
   "the Rocket whose `problem` tag names the root". Two Rockets naming the same
   root yields two conflicting lists. Unspecified; recommendation: treat as
   detached / no list until resolved.
4. **Is the state publisher implicitly an editor?** No — the list does not have
   to include them, and if it does not they cannot revise problems. But they can
   always add themselves in the next head revision, so they hold effective
   control regardless. Recommendation: include them explicitly for clarity.
5. **Empty list vs. no list.** A head with zero `editor` tags is "no list"
   (ordinary rules). There is currently no way to declare "nobody may revise".
   If that is wanted, it needs a sentinel.

## Test checklist

- genesis by a non-editor is accepted and renders
- revision by an editor is accepted; origin stays the creator's;
  `genesis`/`previous` correct
- revision by the **creator** who is not an editor is refused (the override
  actually overrides)
- revision by a non-editor is ignored in head selection but the event still
  parses
- no editor list → every existing behaviour unchanged (regression suite must
  pass untouched)
- head selection falls back to the newest editor revision, then to genesis
- removing an editor drops their revisions from the candidate set
- root problem revision is not gated by the list
- a rover's tree ignores its carrier's list
- a problem with no `A` tag or no Rocket keeps ordinary maintainer rules
