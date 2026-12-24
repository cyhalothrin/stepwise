---
name: decompose
description: "Third step of the stepwise workflow: turn the validated brief into a master plan. First shows the root decisions of the task for approval (stored data, what crosses the service boundary, money rules, algorithms on growing data, irreversible steps). Then cuts the work into units of attention (one kind of work, verified one way, in one place), each a closed box with a contract and three to seven essence criteria; checks the cut (every criterion has one owner, later units add beside earlier ones); orders the units behind a skeleton with stubs; writes the context every worker will read. No line budgets. Creates the feature branch that the task branches merge into."
argument-hint: "[slug]"
disable-model-invocation: true
---

# stepwise: decompose

Read `${CLAUDE_PLUGIN_ROOT}/references/common.md` first. Inputs: `brief.md` and
`validation.md` in `docs/stepwise/<slug>/`. Without them, say so and name the command.

The master plan answers five questions: which decisions the whole task rests on, which
units the work consists of, what each takes and returns, what each must do, and in what
order they are built. Apart from the root decisions of Step 1, it treats every unit as
a closed box. How a box is built inside is decided later, in `plan`, by whoever reads
that code in depth; guessing it here is how a cut goes wrong.

Everything you need should already be in the brief and the validation. When it is not:

- **A small fact** (does this package exist, which port does that service use): read
  just enough code to answer it and say that you did.
- **A gap that changes the direction**: stop and send it back to `validate`.
- **A choice of values** the documents left open: ask the user at the gate, in the
  plan's "Open questions".
- **An older brief or validation** without "Criteria of the whole task" or "Kinds of work":
  derive the section from what the document does say, mark it as derived in the plan,
  and have the user confirm it at the gate.

Where the validation's "Decisions" narrow or change what the brief says, the
validation wins: it is later and was decided against the code. Name each such
difference in "Open questions" so the user sees it once more.

## Step 1. Root decisions

Before any unit is proposed, find the decisions the whole task rests on and show them
to the user on their own. A decision is a root decision when changing it later would
change two or more units, change another service, or cannot be undone. Left inside the
plan of one unit, such a decision is first seen when that unit is planned, after the
others were planned around a guess.

Look in five places:

- **What is stored.** Every table, file or cache entry the task adds or changes: its
  key, its fields, and what is deliberately not stored.
- **What crosses the service boundary.** A message, a response, an event or a file
  that another service or another team reads or writes.
- **Money rules.** A formula, a rounding, an order of application: anything that
  changes an amount.
- **Algorithms whose cost grows with the data.** What is loaded, how many times, and
  what is held in memory.
- **What cannot be undone.** A migration that drops or rewrites data, a message that
  cannot be recalled, a change others will build on before it can be reverted.

This is the one place where `decompose` opens a box. Along each candidate read the
code in depth: the tables and their keys as they are today, the message as it is sent
now, the current formula. A root decision shown as a guess is worse than none.

Show each one as the thing itself, not as a sentence about it:

```markdown
### R1. <what is decided, in one phrase: "Where applied discounts are stored">

- **Kind.** <stored data | crosses the service boundary | money rule | algorithm on growing data | irreversible>
- **Decision.** <the thing itself: a table sketch with its key, a formula, a list of fields>
- **Example.** <one case on data: this order in, this row or this amount out>
- **Volume.** <only for an algorithm: rows and calls per run in production | unknown, I need your figure>
- **Simpler option.** <what it is and why it is not enough | none, this is the simplest>
- **Source.** <the user's words | validation decision N | my proposal>
```

- A decision that `validation.md` already settled is not asked again. Show it in its
  concrete form and name the decision number as the source.
- When the production volume is not in the documents and the code cannot tell, ask for
  it. Do not estimate.
- Do not pad the list. A choice that stays inside one unit and can be changed there
  later is not a root decision; it waits for `plan`.

Show the root decisions in one short message with nothing else in it: no units, no
order. Ask "Are the root decisions right?" and wait. Corrections are made here, while
no cut depends on them yet. When the task has none (it stores nothing new, sends
nothing outside the service, changes no money rule and loads no growing data), say so
in one line with what you checked and go on to Step 2 without a question.

## Step 2. Units

Take the kinds of work from `validation.md` ("Kinds of work") and lay the task out as
units of attention: one kind of work, one way of verification, one place (see
common.md). Typical shape for a new path in a hexagonal service: a pure core, the
repository or other adapters one at a time, the orchestration that calls them, the
application shell.

- **Contracts as code belong to the skeleton.** In a new path, the ports, the dto and
  the wiring are not a unit of their own: the skeleton writes them, because the stubs
  cannot exist without them. Build files, linter rules and generator config go to the
  shell too, unless the validation names another home for them.
- **One adapter is one external system behind one port.** Reading and writing the
  same tables through the same generated code is one unit. Two adapters to two
  systems are two units.
- **Pull the pure logic out into its own unit.** Anything that decides (matching,
  pricing, validation rules) can be a function of data with no I/O. Its tests then hit
  one point without doubles, and the orchestration around it is tested separately with
  the logic as a black box.
- **One unit, one task.** Do not cut inside a box. In particular, do not cut an
  algorithm by the stages, phases or rule names the brief happens to use: rules that
  affect each other's outcome are one unit, however many there are. The check is the
  question "does rule B change the outcome of cases rule A already decides?". If
  yes, they live together.
- **Size is not a reason to cut.** There is no number of lines in this workflow. A
  large pure core is one unit; `plan` will give it stops.
- **Every root decision gets one owner**: the unit that builds it. The repository
  that owns the table, the pure core that owns the formula, the adapter that sends the
  message. The other units rely on it. A root decision that two units would each build
  half of means those two are one unit, or a contract between them is missing.

A wide mechanical refactor whose blast radius hits every call site at once is cut
differently: expand, migrate, contract. Add the new form beside the old, move call
sites in batches, delete the old form. Each batch is a unit.

## Step 3. Contracts

For every pair of units where one uses the other, write the contract: a signature in
the project's style, and **what the result carries**. You have not opened the boxes,
so the names are provisional: the plan of the skeleton, which reads the code, fixes
them, and from then on they are law. What the result carries is not provisional; it
is the part of the contract the user approves here. A stub will stand behind this contract
until the real unit arrives, and a stub hides a missing field perfectly. Ask of each
contract: what will the consumer need from the result that is not in it yet (the
reason for a refusal, the evidence for a log line, an id for the next call)?

A consumer takes its dependency from outside, as a function or as a small interface it
declares itself, in the form the project's rules prefer. That is what lets its tests
pass a double and lets the two units be built in parallel.

## Step 4. Essence criteria

For each unit write its essence criteria in the form its kind of work calls for (the
table in common.md): examples for a pure core, what is selected and what is not for a
repository, scenarios for orchestration, an observable run for the shell. They are the
unit's reason to exist, in words the user would use; edge cases wait for `plan`.
Usually there are three to seven. That is an observation, not a quota: never fold two
rules into one sentence to stay under seven. List what there is, and let check 3
below ask its question.

What is behaviour and what is the inside of the box: anything that changes an outcome
the user would notice is behaviour and gets a criterion, even when it sounds like
design. Which rule wins when two disagree, what happens when a signal is silent, in
what order things are tried when the order changes the result: all criteria. How the
code arrives at the outcome is the inside.

For a repository, go through every dimension of the selection and say what is in and
what is out: which states, which owners, which empty or zero values. Most data
surprises surface here, while they are still a sentence and not a migration.

Take the criteria of the whole task from the brief ("Criteria of the whole task") and keep
them in the plan as they are.

## Step 5. Test the cut

Run these checks and show their results in the plan; the user judges the cut by them.

1. **Every rule has exactly one owner.** Walk every rule of behaviour in the brief and
   the validation and assign each to one unit's criteria. A rule that needs two units
   to be checked means those two are one unit, or the contract between them is
   missing something. Leave no rule unassigned.

   The criteria of the whole task are handled separately, each one of two ways. Either
   one unit can prove it alone, and then it is listed in that unit's card. Or it is
   true only when several units work together ("the checkout shows the discount"): then it has no
   single owner by nature, it stays in "Verification of the whole task" with the units that
   contribute named, and `finish` checks it. Non-goals and constraints are not
   criteria to own; they are kept by the absence of code.
2. **Units add beside each other.** For each unit, state how it relates to the code of
   the others: "beside" (new files and symbols), "calls" (uses a contract),
   "replaces a stub", "adds to a shared file" (a dependency in `go.mod`, a target in
   the Taskfile, generated code), or "rewrites". Shared files are named in the
   card. Two units that add to the same shared file are not parallel, unless the
   addition can move into the skeleton. "Rewrites" is not a cut: a unit that
   must change the body of what another one produced is the same unit. Merge them or
   cut elsewhere.
3. **More than seven essence criteria on one unit.** Ask whether it is two boxes with a
   contract between them. If it is honestly one, leave it whole and say so.
4. **One way of verification per unit.** A unit whose criteria need both table tests
   and doubles holds a pure part and an orchestration part; separate them.
5. **Every root decision has one owner.** Name the owning unit and the units that rely
   on it. A decision without an owner, or with two, is a cut to redo.

## Step 6. Order

- **A skeleton with stubs comes first** when the task builds a new path: the binary
  starts and walks the whole path, with a stub file in place of every unit (see
  "Stubs" in common.md). The skeleton writes the contracts as code (ports, dto), the
  wiring, and the stubs. The stub of the orchestration is what walks: it calls the
  other stubs in the order of the real path. Every stub is constructed the way the
  real unit will be, with the same dependencies, so replacing it never touches the
  wiring. It proves the wiring and the contracts before any logic exists. When the task changes an existing path, the path is already there and no
  skeleton is needed.
- **Then the units**, each replacing its stub. Units behind frozen contracts do not
  wait for each other: mark what can run in parallel. Honest dependencies only;
  artificial serialization wastes the user's time, false parallelism produces merge
  conflicts.

- **Plans are written in another order than the code.** The plan of the skeleton
  comes first, because it fixes the names. Then the units that own a root decision:
  their plans turn the decision into exact definitions that the other plans refer to.
  Then the rest.

Each task gets its own branch, `stepwise/<slug>/T<n>`, from the feature branch or from
the branch of the task it depends on.

## Branches: ask, do not guess

Before writing the plan, look at the current branch.

- On `master` or `main`: the trunk is that branch, the feature branch will be
  `feature/<slug>` created from it. Say so in the plan; no question needed.
- On any other branch: ask, with three options, and wait. "We are on branch `<x>`. Is it
  the trunk to create `feature/<slug>` from? Or is `<x>` itself the integration branch
  of this task? Or should I create `feature/<slug>` from `master`?" The answer goes into the
  plan's **Branches** line. Guessing here costs a wrong base for every task branch.

## plan.md

No line cap. Show it in the message as ordinary markdown, not in a code fence; write
it after the yes. The table stays narrow; everything that needs a sentence goes into
the unit's card under it. The root decisions were approved in Step 1: in the message
give only their titles with the owners, in the file write them in full.

```markdown
# <Name> — plan

**Context for the worker.** <One or two paragraphs that every worker session will read:
why the whole task exists, what is already decided, what is not in it. Written so that
someone without the history understands what they are doing and why. Do not compress it for brevity.>

**Based on.** [brief.md](brief.md) · [validation.md](validation.md) · decisions 1–N there.

**Branches.** Trunk `master` · integration `feature/<slug>` · tasks `stepwise/<slug>/T<n>`.

## Criteria of the whole task

1. <from the brief, as is>

## Root decisions

<none: the task stores nothing new, sends nothing outside the service, changes no money
rule and loads no growing data | the decisions below, as approved in Step 1>

### R1. Where applied discounts are stored

- **Kind.** stored data
- **Decision.** <the table sketch with its key>
- **Example.** <this order in, this row out>
- **Simpler option.** <what it is and why it is not enough>
- **Source.** <the user's words | validation decision N | my proposal>
- **Owner.** T3. Relied on by T2, T4.

## Tasks

| Task | Unit | Kind of work | How it is verified | Depends on | Parallel with |
|---|---|---|---|---|---|
| T1 | Skeleton | shell | running the binary | — | — |
| T2 | Matcher | pure core | table tests | T1 | T3 |
| T3 | Loading orders | repository | the selection in words, reading the query | T1 | T2 |
| T4 | Run | orchestration | tests with doubles | T1 | T2, T3 |

## Units

### T2. Matcher

- **What it is.** <one or two phrases: what it takes, what it returns, what it is for>
- **Boundaries.** We touch: `…`. We do not touch: `…`.
- **Relation to other code.** Replaces the stub `…_stub.go` from T1; the rest is beside.
- **Essence criteria.**
  1. <example: with this data the discount applies>
  2. <example: with that data it does not, for this reason>
- **Shared files.** <none | `go.mod`: dependency X>
- **Root decisions.** <none | owns R2; relies on R1>
- **Criteria of the whole task it proves alone.** 2.

### T3. …

## Contracts

- T2 → T4: `func Match(order dto.Order) []dto.DiscountMatch`; a match carries the discount,
  the reason and the signals it is based on. The names are provisional until the plan of T1.

## Check of the cut

- Every rule of the brief and every criterion of the whole task has one owner: <yes |
  what is left without an owner or with two>.
- No unit rewrites another unit's code: <yes | which one does and why it is left so>.
- Units with more than seven essence criteria: <none | which one and why it is one box>.
- Every unit has one way of verification: <yes | which one mixes them and why>.
- Every root decision has one owner: <yes | none in this task | which one has none or two>.

## Verification of the whole task

- <a criterion of the whole task that is true only when units work together>: involves
  T3, T4, T5; we check it with: <a command, a run, a test environment>

## Open questions

- <a choice the documents left open; a place where the validation narrowed the brief;
  a section derived from an older document> — <what I propose>

## Journal

- <date> plan approved.
```

Contracts are how a worker learns what another unit produces without reading its
diff. Say what the result carries; the exact names are fixed in code by the skeleton.

## After the yes

1. Create the feature branch from the trunk (unless the user said the current branch is
   the integration branch) and check it out.
2. Write `plan.md`. Commit `docs/stepwise/<slug>/` as a whole on the feature branch: the
   brief and validation written by earlier steps are still uncommitted and belong
   here, not on the trunk.
3. Tell the user: "The plan is written, branch `feature/<slug>` is created. Next is
   `/stepwise:plan <slug> T1`." Name the first unit in the order of planning from
   Step 6, and say which plans follow it and why.

Gate before all of that: "Are the units, the criteria and the order right?"
