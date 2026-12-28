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
which parts of the code the goal touches, how similar features are built today, what
the tests look like there, what the deployment and config paths are, and what the data
the task will read actually contains: states, flags, empty and zero values, rows that
look wrong. Give these to two
or three read-only Explore agents, each with a distinct area, and ask for file:line
evidence and prevalence ("done this way in 7 of 9 places"). Keep your own context for
judgment; the agents do the reading.

While they work, read CLAUDE.md, AGENTS.md and the project's own skills or rules. These
are the user's standing decisions; a plan that contradicts them will be rejected.

Look also through the skills available in this session for those written for the
language, the framework or the architecture of this code, and load the ones that apply.
One of them may be a companion of stepwise: its description says so, and it names the
kinds of work such code usually has. A skill describes the usual shape and the
repository has the actual one, so check what it says against the code before you repeat
it.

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
| Client errors are mapped to our own codes through one helper | `clients/*`, 4 of 4 | yes | the callers read the code from there |
| Connection settings are copied into every client | `config/clients:40-90`, 3 places | no | already duplicated; there will be no fourth, see decision 2 |
```

"No" and "partially" rows need a reason the user can argue with. A pattern you refuse
to follow is a decision, and decisions belong to the user.

## Step 4. Kinds of work

Name the kinds of work this repository has in the area of the task, where each lives,
what proves its result and how that is verified there today. `decompose` cuts along
these, so they must come from the code, not from a template.

```markdown
**Skills.** <the skills for this stack that you loaded | none>

| Kind of work | Where it lives | What proves the result | How it is verified today |
|---|---|---|---|
| <the project's own name for it> | <paths> | <a row of the table under "Criteria" in common.md> | <the tests and their tool, a command, or "by reading"> |
```

The rows differ from one repository to the next. A backend may have pricing rules,
queries, a client of a payment provider, request handling and start-up. A web front end
may have state functions, components, calls to the backend and whole screens. A data
pipeline may have rules inside queries, loads, exports and a schedule. These are
examples of how far apart the answers are, not a list to choose from.

Say where the repository mixes kinds today (a rule inside the code that handles a
request, a query built in the middle of a calculation). Whether the task follows that or
not is the user's decision, not a default.

## Step 5. The report

One message, then wait. Keep it to what the user has to decide or correct.

```markdown
**Direction.** <Right | right with corrections | I propose another one>: <one or two sentences>.

**What the code says about the brief's questions.**
- <question> → <fact, file:12>

**Kinds of work.** <the line "Skills" and the table>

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

Gate: "Shall I record the decisions in validation.md? Next is `/stepwise:decompose <slug>`,
where you approve the cut, every plan and every unit, or `/stepwise:dispatch <slug>` in a
new session in this same folder (the brief and the validation are not committed yet, so a
new worktree does not have them), where you approve one message and the whole task is
built."
Write the file on the yes; do not commit it, `decompose` commits the directory on the
feature branch.
