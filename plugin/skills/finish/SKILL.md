---
name: finish
description: "Last step of the stepwise workflow, in the master session when every unit is done: verify the whole initiative against the criteria of the whole task, run a fresh-context review of the feature branch against the trunk and relay it, collect leftovers (temporary code included), look back at the cut and offer the user's standing remarks as project rules, each through its own yes, compile the working artifacts into one design document with the criteria and the tests that prove them, delete docs/stepwise/<slug>/ (kept with --keep-plans), and open the PR. Accepted review findings become new units, not inline fixes."
argument-hint: "<slug> [--keep-plans]"
disable-model-invocation: true
---

# stepwise: finish

Read `${CLAUDE_PLUGIN_ROOT}/references/common.md` first. Run on the feature branch.

With `--keep-plans` in `$ARGUMENTS`, or when the user asks for it in words, the plan
directory stays in the repository; only the end of Part 6 changes.

Everything before this step judged one unit at a time. This step judges the whole:
does the merged result do what the brief asked, and is what we leave behind in the
repository worth keeping. Each part ends with a question; do not run them together.

## Part 1. Preconditions

Every `tasks/T<n>.md` is `done`, every task branch is merged into the feature branch,
and every note in `feedback/` is named in the journal of `plan.md` with its decision. If not, print the same table `status`
prints, name what is missing (merges go through `/stepwise:status`, notes through
`/stepwise:replan`), and stop. Finishing around an open note is how a known
problem ships.

## Part 2. Verify the whole

1. Run the **Verification of the whole task** section of `plan.md` as written, and go through
   **Criteria of the whole task** one by one.
2. Run the project's full test and lint commands (CLAUDE.md, the build files, the CI
   config say which) on the feature branch, not part by part.
3. Hold the result against `brief.md`: each **Non-goal** still out, each
   **Constraint** still true. Say which you verified by running something and which
   by reading.
4. Check that no temporary code is left: go through the line **Temporary code** under
   "Joining the parts" in `plan.md`; the task plan that created each piece says where it
   was.

Report as ordinary markdown, then wait:

> **Check of the whole.** <green | what failed>
> **Criteria of the whole task.** 1 ✓ (<how I checked>) · 2 ✓ · 3 ✗ <why>
> **Non-goals and constraints.** <hold | what is violated>
> **Temporary code.** <none left | what is left>
>
> Do we go on to the review of the whole?

## Part 3. Review the whole, relayed

The only place a broad review makes sense. Ask the bundled `/code-review` skill, or a
read-only subagent, to review the diff of the feature branch against the trunk, with
the criteria of the whole task, the root decisions, the unit cards and the decisions
from `validation.md` as its reference. The diff is large; ask for correctness and for the seams between
units in particular:

- a contract used differently than produced; inconsistent error handling;
- logic duplicated between units, or a decision made outside the unit that owns it;
- **a unit that reads as assembled in pieces**: which function was built by more than
  one task, and does it read as written in one sitting;
- **tests that do not assert their criterion**, and behaviour no criterion covers.

Relay the findings exactly as `run` does: one line of consequence, file link, the
reviewer's point, your opinion. Then: "Which of these do we do?"

Accepted findings become **new units**: add a row and a card to `plan.md` (T<n+1> and
on) with the same checks `replan` applies to a new unit, append to the journal, and
tell the user to run `/stepwise:plan <slug> T<n+1>` and then `run`, or
`/stepwise:dispatch <slug>`, which plans and builds all of them. This step does not fix code. The exception is a local change that needs no
design decision and touches no criterion (a rename, a comment, a missing error wrap),
when the user explicitly says "fix it yourself": do it in one commit on the feature branch
and say so.

If new tasks were created, stop here; `finish` runs again when they are done.

## Part 4. Leftovers

Collect and show:

- every `TODO(T<n>)` left in the code, with file links;
- documentation the change touched or should have: README, deployment docs, API docs.
  If the project has a skill for its deployment docs, invoke it; otherwise list what
  needs updating and ask;
- anything in `brief.md` **Not settled yet** that was never resolved.

Ask what to do with each. TODOs and docs that must be fixed before merge are new units
or the "fix it yourself" exception, like review findings.

## Part 5. Retro and standing remarks

Look back at the cut, three to six lines, in chat:

- which units stopped outside the plan and on which trigger;
- which criteria changed after approval, and what `replan` changed;
- where the cut proved wrong: a unit that had to rewrite another, a contract that
  lacked a field, temporary code or a substitute that hid a problem, parts that met
  later than the plan said;
- which units the user could accept from the tests and which needed a line-by-line
  read.

The unplanned stops and what had to be read line by line come from the task results.
A task that left no result file is named as such; do not guess for it.

Then pick what holds beyond this task (common.md, "Standing remarks"). The sources are
the retro above, the journal, the feedback notes, the task results and what the user
said in this session. Leave out what was true of this task only. Show the candidates as
a numbered list, each with the rule, the file and the scope:

> 1. **<the rule in one or two sentences>**
>    File: `.claude/rules/<file>.md` · scope: `services/orders/**` · from: <the note, the journal line or the user's words it comes from>
> 2. …
>
> Which of these do I write down? Tell me too where a scope should be wider.

Write only the ones that got a yes and commit them on the feature branch, so that they
reach the trunk with the PR. Do not record the retro or the remarks in session memory:
the next task may start on another machine. Having no remarks is a normal outcome; say
so and go on.

## Part 6. The design document

The working artifacts have done their job. What outlives the initiative is the
reasoning: why this was built, what was decided and why, how it is shaped, what was
left out. Compile that into **one** document.

Location: `docs/specs/<slug>.md`, unless the project's instructions name another place
(common.md, "Where the files go").

As ordinary markdown, as long as the content needs; show it, then write after the
yes:

> # <Name>
>
> **Why.** <from the brief: what hurt, for whom, why then>
>
> **What was done.** <three to five sentences: how the system behaves now, not a list of files>
>
> ## Decisions
>
> - **<decision>.** <why; what was rejected and why> — <from validation.md>
> - **<root decision>.** <its final concrete form: the table with its key, the formula;
>   the simpler option that was rejected and why> — <from "Root decisions" in plan.md>
> - **<decision of one unit>.** <why; the simpler option that was rejected> — <from
>   "Decisions" in tasks/T<n>.md>
>
> ## How it is built
>
> <the units and the contracts between them, from plan.md and the task plans; where it lives in the code>
>
> ## Behaviour
>
> <for every unit: the criteria in words and the test that proves each>
>
> **<Unit>** — `<the file with its tests>`
>
> | Criterion | Test |
> |---|---|
> | <with this data the discount applies> | <the test's name> |
> | <the selection includes paid orders and leaves out cancelled ones> | <the test's name, or: reading the query <name>> |
>
> ## Deliberately left out
>
> - <non-goals from the brief and what was postponed along the way>
>
> ## What did not go to plan
>
> - <from the feedback notes, the journal and the task results: what was found, how the plan
>   changed and why>

Write it for the colleague who, six months from now, asks "why is it done this way" and
"what is it supposed to do". "Behaviour" is specification by example: the criteria the
user approved, in their final wording, each with the name of the test that proves it.
The description of the criterion matters more than the name: a renamed test is found by
the description, the reverse is not true. For every unit include its essence criteria;
for rules proven on data include the edge cases too, since there the criteria are the
specification. Leave out process: statuses, stops, who approved what.

In the same commit, delete `docs/stepwise/<slug>/` entirely. With `--keep-plans`, delete
nothing there; instead append to the **Journal** in `plan.md`, with the words after the
date exactly as here in any language:
`- <date> /stepwise:finish: closed, design document <path>`. Before making the commit,
say which of the two it does; when the plans stay, say too that they reach the trunk
with the PR. Part 7 is written from the task results
(`tasks/T<n>.result.md`): read them all before this commit.

## Part 7. Pull request

Draft the PR from the feature branch into the trunk. The description comes from the
artifacts, not from the diff: motivation and goal from the brief, decisions from
validation, what was done from the task results, a link to the design document, and
the verification from Part 2. Show the title and description as ordinary markdown and
ask. Only on the yes, create it with `gh pr create`; creating a PR is visible to
others, so never do it on your own initiative. Squash or merge strategy is the user's
call; do not set auto-merge. Then stop.
