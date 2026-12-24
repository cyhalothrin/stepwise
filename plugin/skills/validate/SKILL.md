---
name: validate
description: "Second step of the stepwise workflow: hold the approved brief against the codebase. Collects facts with read-only Explore agents, lists the kinds of work this repository has and how each is verified, builds a pattern catalog (follow / don't / partially), reports mismatches, missed concerns and a simpler alternative, and records the user's decisions in validation.md."
argument-hint: "[slug]"
disable-model-invocation: true
---

# stepwise: validate

Read `${CLAUDE_PLUGIN_ROOT}/references/common.md` first. Input: `docs/stepwise/<slug>/brief.md`.
Without it, say so and point to `/stepwise:understand`.

Now read the code. The brief is the user's intent; this step finds where the codebase
agrees, disagrees, or already decided something the user does not know about. This is
where "this is the old way, the new one is over there" gets said, before any plan exists.

## Step 1. Facts in parallel

Take the brief's "Questions for the code" and "Not settled yet". Add your own fact questions:
which packages and layers the goal touches, how similar features are built today, what
the tests look like there, what the deployment and config paths are, and what the data
the task will read actually contains: states, flags, empty and zero values, rows that
look wrong. Give these to two
or three read-only Explore agents, each with a distinct area, and ask for file:line
evidence and prevalence ("done this way in 7 of 9 adapters"). Keep your own context for
judgment; the agents do the reading.

While they work, read CLAUDE.md, AGENTS.md and the project's own skills or rules. These
are the user's standing decisions; a plan that contradicts them will be rejected.

## Step 2. Read the hot spots yourself

From the findings, read the two to five files the change will actually live in. An
agent's summary is enough to locate code, not enough to plan a change in it.

## Step 3. The pattern catalog

For every pattern the task would touch, decide out loud whether you intend to follow
it. This is the most important output of the step: the user corrects wrong assumptions
here instead of in a thousand-line diff.

```markdown
| Pattern | Where | Follow? | Why |
|---|---|---|---|
| Client errors are mapped to domain codes through one helper | `clients/*.go`, 4 of 4 | yes | the handlers read the code from there |
| Connection settings are copied into every client | `config/clients.go:40-90`, 3 places | no | already duplicated; there will be no fourth, see decision 2 |
```

"No" and "partially" rows need a reason the user can argue with. A pattern you refuse
to follow is a decision, and decisions belong to the user.

## Step 4. Kinds of work

Name the kinds of work this repository has in the area of the task, where each lives
and how each is verified there today. `decompose` cuts along these, so they must come
from the code, not from a template.

```markdown
| Kind of work | Where it lives | How it is verified today |
|---|---|---|
| Pure logic | `…/services/*_matcher.go`, no port imports | table tests, testify |
| Ports and dto | `…/ports/out`, `…/dto` | by compilation |
| MySQL adapter | `…/adapters/out/mysql`, sqlc | tests with sqlmock; no integration tests |
| Orchestration | `…/services/*_service.go` | port mocks through mockery |
| Shell | `cmd/…`, `…/app`, `…/config` | by running the binary |
```

Say where the repository mixes kinds today (logic inside a handler, a query built in a
service): the task should not copy that, and the user decides whether to follow it.

## Step 5. The report

One message, then wait. Keep it to what the user has to decide or correct.

```markdown
**Direction.** <Right | right with corrections | I propose another one>: <one or two sentences>.

**What the code says about the brief's questions.**
- <question> → <fact, file.go:12>

**Kinds of work.** <table>

**Patterns we will touch.** <table>

**What is in the data.** <what the tables and responses the task will read actually hold:
states, flags, empty values; which of it the brief did not account for>

**Not in the brief, but has to be accounted for.**
- <for example: a migration, backward compatibility of an event, a second caller>

**Where the brief and the code disagree.**
- <the brief says X, the code is built as Y, consequences>

**Simpler.** <if there is a simpler way to the same goal: what exactly, and what it costs>

**Decisions I need from you.**
1. <a question with options and your recommendation>
```

If you have more than five decisions to ask, the scope is too large; say so and
propose the split before anything else. If the honest verdict is "one plan in plan
mode is enough", say that too; the pipeline is not obligatory once the code is known.

## Step 6. Write validation.md

After the user answers, write `docs/stepwise/<slug>/validation.md` with these sections
under these headings, since later steps look them up: **"Kinds of
work"**, **"Patterns"**, **"Facts"** (what the code says and what the data contains), and a **"Decisions"** section with one line per decision and the
reason. These bind `decompose` and every task plan.

Gate: "Shall I record the decisions in validation.md? Next is `/stepwise:decompose <slug>`."
Write the file on the yes; do not commit it, `decompose` commits the directory on the
feature branch.
