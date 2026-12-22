---
name: plan
description: "Fourth step of the stepwise workflow: write the plan for one unit from plan.md. Reads the code in depth, decides how the unit is built inside (its parts), writes the full acceptance criteria grouped by part with the name of the test that proves each, and fixes the planned stops between parts. If the unit proves too large it offers stops or a split along a seam that is now visible. One unit per call: written to disk as a draft, shown as rendered markdown, committed after the approval."
argument-hint: "[slug] T<n>"
disable-model-invocation: true
---

# stepwise: plan

Read `${CLAUDE_PLUGIN_ROOT}/references/common.md` first. Inputs: `plan.md` and
`validation.md` in `docs/plans/<slug>/`. `$ARGUMENTS` names the task; with no task,
take the first one that has no `tasks/T<n>.md` or whose file says
`status: needs_replan` or `status: draft`, and say so. "First" is in the order of planning (common.md,
"Root decisions"): the skeleton, then the units that own a root decision, then the
rest as the table lists them. A `needs_replan` file is rewritten from the current
`plan.md`, not patched. So is a `draft` that a session left behind when it ended
before the approval: nobody approved it, and the code may have moved since.

One unit per call. The session does not matter: the same one as `decompose` or a fresh
one per unit, since everything is read from files. What matters is the role. This
step writes the contract of the unit before an implementer exists, and the user
approves it.

`decompose` left the unit as a closed box. Here the box is opened: this is the step
that reads the code in depth and decides how the unit is built inside.

## What to read

1. `plan.md`: the context, the unit's card, the root decisions the card names, the
   contracts, the criteria of the whole task it answers for.
2. `validation.md`: the decisions and the patterns the unit touches.
3. **The task plans of the neighbours**, when they exist: `tasks/T*.md` of every unit
   this one consumes and every unit that consumes it. The contract line in `plan.md`
   is a signature; the neighbour's plan says what it means.
4. The code the unit touches, and the definitions of everything it consumes. A plan
   that guesses a signature is a plan the worker will have to reinterpret.

## Root decisions

The unit's card says which root decisions of `plan.md` the unit owns and which it
relies on. Build on them as they are and refer to them by number (R1); do not restate
them in the task plan. The plan of the owning unit turns the decision into exact
definitions: the DDL, the schema of the message, the function that computes the
amount.

Two findings stop this step, the same way a wrong essence criterion does (see
"Criteria" below). Reading the code shows that a root decision cannot hold as written.
Or the unit needs a decision of the same weight that `plan.md` does not have: one
whose change would change another unit, change another service, or cannot be undone.
Write a note, commit it on the feature branch, stop, and point to `/stepwise:replan`.

## Parts and stops

Decide the parts the unit consists of inside: for a pure core, typically the data it
prepares, the things it derives, the decision, the checks on the decision. Parts are
built in an order where each stands on the previous ones and can be shown working.

Then group the criteria by part. That grouping is what a planned stop is: "stop after
part 2: criteria 4–7 are green". The worker writes until the named tests pass,
commits, stops and shows; the user reads the commits of one group of criteria with the
tests that prove them. The trigger is objective. It is never an amount of code.

- A unit of one part has no planned stops; the user reads its commits after the
  closing summary.
- A unit of several parts stops between parts: N parts give N−1 stops. The last part
  ends in the closing summary, which is its own gate.

**If the unit proves too large** now that its inside is visible (many parts, or far
more criteria than its card suggested), do not quietly plan it anyway. Offer the user
one of two, with your recommendation:

- **Stops**, one session, the whole design in one head. The default.
- **A split into two tasks** along a seam you can now name, when the second half only
  adds beside the first and has criteria of its own. Check it the way `decompose`
  checks a cut: one owner per criterion, no rewriting of the first half. The first
  half must satisfy the unit's contract on its own, because it is the one that
  replaces the stub; if the contract cannot hold until the second half exists, this
  is not a seam, use stops.

  Show the split as part of this gate: the two cards, each with its own essence
  criteria taken from the original card, nothing lost and nothing added. On the yes,
  in `plan.md`: the first half keeps the number T<n>, the second takes the next free
  number; replace the card with the two; add the row; update **Contracts**,
  "Depends on" and "Parallel with" of every unit that named T<n>; add a journal line.
  Then plan the first half now and the second with its own call.

## How to show it

Write the plan to `docs/plans/<slug>/tasks/T<n>.md` first, with `status: draft`, and
then show it. A plan that exists only in chat cannot be opened in an editor or linked
from a message, and a long session can lose it. Do not commit the draft. On a
correction, change the file and show the changed sections again.

The user reads the plan in chat and corrects it there, so render it as ordinary
markdown: headings, lists, tables. Never wrap the plan in a code fence; the app would
show raw text instead of a document. The header block is for tools and goes only into
the file; in chat, state the same facts in one line under the title ("branch …, from …").
Fences are fine for the "Verification" commands and for code.

No line cap. Write what the worker needs and nothing it already has in `plan.md` or
`validation.md`; link those instead of restating them.

## File format

`docs/plans/<slug>/tasks/T<n>.md`:

```markdown
---
task: T2
slug: order-discounts
status: planned
branch: stepwise/order-discounts/T2
base: feature/order-discounts
---

# T2. <Name as an imperative: "Decide which discounts apply to an order">

**Why.** <Two or three sentences: the place of this unit in the whole task, a link to plan.md.>

## Decisions

- <decision> — <why, a link to validation.md or to the root decision R<n> if it comes from there>

## Design

1. **<Part 1>** — <what it does and what it stands on>
2. **<Part 2>** — …

## Files

| File | Action |
|---|---|
| `…/discount_matcher.go` | new: … |
| `…/discount_matcher_stub.go` | delete: the stub from T1 |

## Details

- <exact signatures, mappings, edge cases, what to do on an error>

## Contracts

- Consumes: <what comes from other units, the exact signature>
- Produces: <what others will take, the exact signature and what the result carries>

## Acceptance criteria

**Part 1. <name>**

| # | Criterion | Test |
|---|---|---|
| 1 | <essence 1 from plan.md, word for word> | `TestMatch/applies_by_category` |
| 2 | <edge case of essence 1> | `TestMatch/category_matches_two_discounts` |

**Part 2. <name>**

| # | Criterion | Test |
|---|---|---|
| 3 | … | … |

## Stops

1. After part 1: criteria 1–2 are green.

Part 2 is the last one: it ends in the closing summary, criteria 3–6.

## Verification

```bash
go test ./internal/…/services/... -run TestMatch -v
task lint
```

## Boundaries

- We touch: <packages>
- We do not touch: <packages and reasons>
- Kind of work: <pure core: imports only the standard library and the dto>
```

### Header keys

- `status`: `draft`, `planned`, `in_progress`, `review`, `done`, `needs_replan`. This
  step writes the file as `draft` and moves it to `planned` on the user's yes. A
  worker moves it to `in_progress` and `review`; `done` is set at the merge by whoever
  merges, the worker or `status`; `needs_replan` by `replan`, only while the task has
  no branch.
- `branch`: the worker creates it.
- `base`: the feature branch from `plan.md` **Branches**. Do not predict here what will be
  merged by the time the task starts: `run` checks the unit's dependencies at its
  start and, when one of them is still unmerged at `review`, builds from that task's
  branch instead.

## Criteria

- **The essence criteria from the unit's card come first, word for word.** Edge cases
  follow the one they belong to. Nothing here may contradict the essence. If reading
  the code shows an essence criterion or a contract is wrong, do not fix it quietly in
  the task plan: write a note in `docs/plans/<slug>/feedback/` in the format `run`
  uses, commit it on the feature branch, stop, and point to `/stepwise:replan`.
- **Every criterion names its test.** The name of the test or subtest repeats the
  criterion in the project's naming style, so that the list of passed tests reads as
  the list of criteria. For a repository without integration tests the "Test" column
  says how it is checked instead: the query to read, the dry-run figure to compare.
- **Expected results are part of the criterion.** Say what the outcome is, not only
  that there is one. The worker will copy these expectations into tests and may not
  change them.
- **Frozen once approved.** The worker may neither add nor drop a criterion. New ones
  discovered during implementation go into a `feedback/` note and come back through
  `replan`. This is the rule that stops review loops from manufacturing scope.

## Stubs

When the unit is the skeleton, list the stub files it creates, one per later unit:
the exact names and signatures from **Contracts**, and what each returns. When the unit
replaces a stub, the "Files" table says which file it deletes, and the real file
declares the same names. See "Stubs" in common.md.

## Gate

Show the plan, ask "Do we approve the plan of T<n>?". On the yes, set
`status: planned` in the file, commit it on the feature branch, and say what comes
next. A draft is never committed: without the yes it stays in the working tree as it
is.

> T3 is written. The next plan: `/stepwise:plan <slug> T4`. When all the plans are ready,
> start every unit in a new session: `/stepwise:run <slug> T1`, parallel ones
> in separate worktrees.

The next plan is the next one in the order of planning (common.md, "Root decisions").
The user may reorder or skip tasks; follow them.
