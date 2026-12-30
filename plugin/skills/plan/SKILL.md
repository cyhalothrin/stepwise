---
name: plan
description: "Fourth step of the stepwise workflow: write the plan for one unit from plan.md. Reads the code in depth, decides how the unit is built inside (its parts), writes the full acceptance criteria grouped by part with the name of the test that proves each, and fixes the planned stops between parts. The file has a short part for the user's approval (decisions, data, load, departures from the card, questions) and a complete part for the worker; chat shows the first. If the unit proves too large it offers stops or a split along a seam that is now visible. One unit per call: written to disk as a draft, checked once by a fresh-context agent, shown as rendered markdown, committed after the approval."
argument-hint: "[slug] T<n>"
disable-model-invocation: true
---

# stepwise: plan

Read `${CLAUDE_PLUGIN_ROOT}/references/common.md` first. Inputs: `plan.md` and
`validation.md` in `docs/stepwise/<slug>/`. `$ARGUMENTS` names the task; with no task,
take the first one that has no `tasks/T<n>.md` or whose file says
`status: needs_replan` or `status: draft`, and say so. "First" is by the line **Order of
planning** in `plan.md`; without that line, the units that own a root decision and then
the rest as the table lists them. A `needs_replan` file is rewritten from the current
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
   contracts, "Joining the parts", the criteria of the whole task it answers for.
2. `validation.md`: the decisions, the patterns the unit touches, and the skills named
   under "Kinds of work"; load those.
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
amount. An assumption has nothing to define: the plan of its owner says how it is
checked before the code.

Two findings stop this step, the same way a wrong essence criterion does (see
"Criteria" below). Reading the code shows that a root decision cannot hold as written.
Or the unit needs a root decision that nothing settles (common.md, "Root decisions").
Write a note, commit it on the feature branch, stop, and point to `/stepwise:replan`.

## Parts and stops

Decide the parts the unit consists of inside: for a set of rules, typically the data it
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
  half must satisfy the unit's contract on its own, because other units rely on it from
  its merge on; if the contract cannot hold until the second half exists, this is not a
  seam, use stops.

  Show the split as part of this gate: the two cards, each with its own essence
  criteria taken from the original card, nothing lost and nothing added. On the yes,
  in `plan.md`: the first half keeps the number T<n>, the second takes the next free
  number; replace the card with the two; add the row; update **Contracts**, "Depends on"
  and "Parallel with" of every unit that named T<n>; update **Order of planning**, the
  temporary code that T<n> was to remove, and the owners of root decisions; add a
  journal line.
  Then plan the first half now and the second with its own call.

## Two readers, two parts

A task plan has two readers. The user approves it and has to see every choice that is
theirs to make. The worker builds from it and needs complete instructions. One text
written for both grows to the size the worker needs, and the user's choices drown in
it. So the file has two parts:

- **"For approval"** holds what the user decides: the decisions, the data, the load,
  the criteria in short, the departures from the card, the questions. This is what
  chat shows.
- **"For the worker"** holds what it takes to build the unit: design, files, details,
  implementation notes, contracts, the full criteria table, stops, verification,
  boundaries. It stays in the file, and the user can open it at any time.

Nothing is dropped from the file to make it shorter, and there is still no line cap.
The first part is short because of what belongs in it. In both parts write nothing the
reader already has in `plan.md` or `validation.md`; link those instead of restating
them.

What goes into the part for approval:

- **Decisions.** Every choice that passes the test of "Decision or implementation
  note" below: each with its reason, the simpler option that was considered, and where
  it comes from.
- **Data.** Only when the unit stores or sends data: the tables with their keys and
  fields, or the message; what is kept, where each field comes from, what is
  deliberately left out. The unit that owns a root decision gives its exact definition
  here, the DDL or the schema. A unit that relies on one names it by number.
- **Load.** Only for storage and for an algorithm on growing data: rows, queries per
  run and memory at production volume. When the volume is not known, write "unknown, I
  need your figure" and ask; do not estimate.
- **Criteria.** One or two lines: the essence criteria of the card stand unchanged, and
  the edge cases are in "Acceptance criteria" below. Then the edge cases where you
  chose the behaviour (see "Criteria" below).
- **Departures from the card.** Where the plan differs from the unit's card in
  `plan.md`: a boundary that moved, a shared file, a relation to other code that turned
  out different. An essence criterion or a contract is never a departure: a wrong one
  is a note and a `replan` (see "Criteria" below). The names of a contract that this
  unit is the first to write in code are not a departure either: `plan.md` holds them as
  provisional, and this plan fixes them. On the yes, make the same change in
  the card and add a journal line, so that the card and the task plan do not disagree.
- **Questions.** What you could not decide, with your recommendation. The plan is
  approved after they are answered; the answers become decisions.

"Decisions", "Departures from the card" and "Questions" are always there, with "none"
when there is nothing to say. "Data" and "Load" are left out when they do not apply.

## Decision or implementation note

Every choice you make while planning goes into the file. One test says into which
part. Would changing the choice change any of these?

1. The result that a user or another service sees.
2. What is stored or sent.
3. The contract between units, or the unit's card.
4. The load in production.

- **One yes: a decision.** It goes under "Decisions", in the part the user approves.
- **Four noes: an implementation note.** How a function is divided, which helper is
  reused, an order of steps that does not change the outcome. It goes under
  "Implementation notes", in the worker's part.
- **Not sure: a decision.** A choice that was shown without need costs the user one
  line. A decision hidden among the notes costs a rework after the unit is built.

Do not restate what was decided upstream. A decision of `validation.md`, a root
decision or a line of the unit's card that the plan simply follows is a reference, all
of them in one line: "Builds on validation decisions 2 and 5, R1". It becomes an item
of its own only when the plan narrows it, extends it, or applies it where its text
does not settle the case; then the item says what the plan added.

The test sorts, it does not trim. Nothing is removed from the file to make the first
part look short, and nothing is added to it to make it look thorough.

## How to show it

Write the plan to `docs/stepwise/<slug>/tasks/T<n>.md` first, with `status: draft`, have
it checked ("Check before showing" below), and then show it. A plan that exists only
in chat cannot be opened in an editor, linked from a message or handed to a checker,
and a long session can lose it. Do not commit the draft. On a correction, change the
file and show the changed sections again.

In chat show, in this order:

1. the title, and under it the facts of the header in one line ("branch …, from …");
   the header block itself is for tools and goes only into the file;
2. the line about the check;
3. **Why**;
4. the part "For approval", whole;
5. one line about the worker's part with a link to the file: "For the worker: 3 parts,
   2 stops, the criteria table — [tasks/T2.md](docs/stepwise/<slug>/tasks/T2.md)".

Render it as ordinary markdown: headings, lists, tables. Never wrap the plan in a code
fence; the app would show raw text instead of a document. Fences are fine for code,
such as a table definition under "Data". When the user asks about something in the
worker's part, show that section too.

## File format

`docs/stepwise/<slug>/tasks/T<n>.md`:

````markdown
---
task: T2
slug: order-discounts
status: draft
branch: stepwise/order-discounts/T2
base: feature/order-discounts
---

# T2. <Name as an imperative: "Decide which discounts apply to an order">

**Why.** <Two or three sentences: the place of this unit in the whole task, a link to plan.md.>

## For approval

### Decisions

Builds on: <validation decisions 2 and 5, R1 | nothing upstream>.

- <decision> — <why>. Simpler option: <what it is and why it is not enough>.
  Source: <the user's words | validation decision N | my proposal>

### Data

<the tables with keys and fields, or the message: what is kept, where each field comes
from, what is left out; for the owner of a root decision, the exact definition>

### Load

<rows, queries per run and memory at production volume | unknown, I need your figure>

### Criteria

Essence criteria 1–5 of the card stand unchanged. The edge cases are in "Acceptance
criteria" below.

Edge cases where I chose the behaviour:

- <number in the table>. <edge case> — <what I chose; what the alternative was> | none

### Departures from the card

- <what differs from the unit's card in plan.md, and why | none>

### Questions

- <what I could not decide> — <my recommendation> | none

## For the worker

### Design

1. **<Part 1>** — <what it does and what it stands on>
2. **<Part 2>** — …

### Files

| File | Action |
|---|---|
| `<path>` | new: … |
| `<path>` | delete: <the temporary code from T1> |

### Details

- <exact signatures, mappings, what to do on an error; nothing that "Data" already says>

### Implementation notes

- <a choice whose change would alter neither the result, nor the data, nor a contract,
  nor the load> — <why this way>

### Contracts

- Consumes: <what comes from other units, the exact signature>
- Produces: <what others will take, the exact signature and what the result carries>

### Acceptance criteria

**Part 1. <name>**

| # | Criterion | Test |
|---|---|---|
| 1 | <essence 1 from plan.md, word for word> | <the test's name, in this project's style> |
| 2 | <edge case of essence 1> | <…> |

**Part 2. <name>**

| # | Criterion | Test |
|---|---|---|
| 3 | … | … |

### Stops

1. After part 1: criteria 1–2 are green.

Part 2 is the last one: it ends in the closing summary, criteria 3–6.

### Verification

```bash
<the project's command that runs the tests of this unit>
<the project's lint command>
```

### Boundaries

- We touch: <modules or directories>
- We do not touch: <the same, with reasons>
- Kind of work: <its name in validation.md, and what code of this kind does not use here:
  for rules proven on data, no storage, network or clock>
````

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
  the task plan: write a note in `docs/stepwise/<slug>/feedback/` in the format `run`
  uses, commit it on the feature branch, stop, and point to `/stepwise:replan`.
- **The edge cases are yours, and the user sees the ones where you chose.** Of every
  edge case ask whether the essence criterion it belongs to already settles its
  outcome.
  - *It does.* The edge case only makes a boundary explicit. It goes into the table.
  - *It leaves the outcome open and you picked one.* It goes into the table and into
    "Criteria" of the part for approval, as a choice: what happens, and what the
    alternative was.
  - *It belongs to no essence criterion.* That is behaviour nobody asked for: drop it.
    When the unit cannot work without it, show it as a choice and say that no essence
    criterion covers it.
  - *It contradicts an essence criterion, or makes one hold in fewer cases than its
    words say.* That is not an edge case. Either it is wrong and goes, or the essence
    criterion is wrong, and that is the note of the rule above.
- **Every criterion names its test.** The name of the test or subtest repeats the
  criterion in the project's naming style, so that the list of passed tests reads as
  the list of criteria. Where the project has no way to test a criterion (a query with
  no engine to run it, a screen nobody renders in tests), the "Test" column says how it
  is checked instead: the query to read, the dry-run figure to compare, the page to open.
- **Expected results are part of the criterion.** Say what the outcome is, not only
  that there is one. The worker will copy these expectations into tests and may not
  change them.
- **Frozen once approved.** The worker may neither add nor drop a criterion. New ones
  discovered during implementation go into a `feedback/` note and come back through
  `replan`. This is the rule that stops review loops from manufacturing scope.

## Temporary code

When the unit leaves temporary code for later units (common.md, "Joining the parts"),
list each piece under "Details": where it is, what it does instead of the real thing,
which task removes it. A piece that the list in `plan.md` does not have is added there
with the yes. When the unit replaces temporary code, the "Files" table says what is
deleted, and "Details" say how the callers reach the real thing: unchanged, or which of
them change. How this is done in one language or another is described by the skill named
in `validation.md`, or follows from the code.

## Check before showing

Once the draft is on disk, and before the user sees anything, have it checked by a
read-only subagent with a fresh context. You wrote the plan and will read into it what
you meant. The user would otherwise be the only check, and with the worker's part
behind a link they no longer read all of it.

Give the agent files, not your conversation: the path of the draft; `plan.md` with the
unit's card, "Root decisions" and "Contracts"; "Decisions" and "Facts" of
`validation.md`; the task plans of the neighbouring units; the repository itself. Do
not tell it what you decided or why. What is not in the files does not exist for the
worker either.

Ask for exactly five checks:

1. **Edge cases against the essence.** Every edge case in the criteria table belongs
   to an essence criterion, does not contradict it, and does not make it hold in fewer
   cases than its words say. An edge case whose outcome the essence criterion leaves
   open is listed under "Criteria" in the part for approval.
2. **Decisions among the notes.** No item under "Implementation notes" or "Details"
   passes the four questions: the result seen from outside, what is stored or sent, a
   contract or the card, the load in production.
3. **Facts about the code.** Every statement about existing code names a file and a
   line and is true there. A statement that rests on a mock-up, on a neighbour's plan
   or on a line of `validation.md` and was not looked up in the code is reported.
4. **Contracts.** Names, signatures and what a result carries match "Contracts" in
   `plan.md` and the plans of the neighbouring units, in both directions. Where this
   unit is the first to write a contract in code, its names replace the provisional ones
   in `plan.md`, and only what the result carries is compared.
5. **Coverage.** Every essence criterion of the card has a row with an expected result
   and a test, or a check where the project has no test for it. Every difference from the
   card is named under "Departures from the card".

What `validation.md`, a root decision, the card or "Contracts" of `plan.md` already
settles, and the draft only follows, is not a finding under checks 1, 2 and 5. Where
the draft narrows it, extends it or contradicts it, it is.

A finding is the number of the check, the place in the draft, and the evidence: the
line of code, the line of the other document, the essence criterion. Without evidence
it is not a finding; tell the agent to report nothing rather than guess. It does not
judge style, names, wording, or whether another design would be better. A checker
asked for more finds more, in sound text too.

Act on the findings once:

- **A wrong fact, a gap in coverage** (checks 3 and 5): look at the evidence yourself
  and correct the draft. These have one right answer.
- **A mismatched contract** (check 4): look at the evidence yourself. Correct the draft
  when `plan.md` settles the point and the draft is what is wrong, or when the draft
  only misquotes the neighbour's plan. When the neighbour's plan would have to change,
  or either side could, do not fit the draft to the neighbour: put the mismatch under
  "Questions" with your recommendation. Do not edit the neighbour's plan here. When the
  user's answer changes it, write a note that names that unit in
  `docs/stepwise/<slug>/feedback/`, in the format `run` uses, commit it together with this
  plan, and point to `/stepwise:replan`.
- **A choice** (checks 1 and 2): do not settle it. Move it to where the user sees it:
  the edge case into "Criteria" of the part for approval, the item into "Decisions".
- **A finding you do not agree with**: leave the draft as it is and say so in the line
  about the check.
- **A finding that an essence criterion, a contract or a root decision is itself
  wrong** is not corrected in the draft. It is the note described under "Criteria" and
  "Root decisions".

One pass. Do not send the corrected draft back: a second round finds new things in
sound text, and that loop is what this workflow avoids.

Tell the user in one line: "Checked by a fresh agent: 4 findings. Corrected 2 facts and
1 contract name, moved 1 edge case into your part." With nothing found: "Checked by a
fresh agent: no findings." When no subagent is available, say "Not checked by a fresh
agent". Do not read the draft over yourself and call that the check.

## Gate

Show the plan, ask "Do we approve the plan of T<n>?". On the yes, set
`status: planned` in the file, commit it on the feature branch, and say what comes
next. A draft is never committed: without the yes it stays in the working tree as it
is. The same commit brings `plan.md` in line, with a journal line: the card when the plan
departs from it, **Contracts** when the plan fixes their names, the list of temporary
code when the plan adds to it.

> T3 is written. The next plan: `/stepwise:plan <slug> T4`. When all the plans are ready,
> start every unit in a new session: `/stepwise:run <slug> T1`, parallel ones
> in separate worktrees.

The next plan is the next one in the line **Order of planning** of `plan.md`.
The user may reorder or skip tasks; follow them.
