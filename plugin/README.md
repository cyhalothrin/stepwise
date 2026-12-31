# stepwise

A plugin for medium and large tasks, where you need to correct the agent before it
drifts and do not want to review a thousand lines at once. Ten explicit commands and
two paths: approve every step, or approve one message and get the whole task built.

## Why

An agent writes a good plan and then, while executing it, satisfies a reviewer, a test
or a constraint of its own with a hack: copy-paste, broken layering, config in three
places. The cause is not the plan but a long context with no human nearby, and a
"reviewer → fixer" loop that invents its own scope.

stepwise does four things:

- every step ends with your "yes", the next one does not start by itself (on the
  autonomous path, `dispatch`, there is one "yes" before code);
- work is cut into **units of attention**, not into amounts of code: one kind of work,
  one way of verification, one place. A set of rules, the code that talks to one outside
  system, the code that connects the parts, the thing that starts. You hold one question
  in your head per unit;
- behaviour is said in words before code and is then visible in tests. A unit has a
  short list of criteria, and the tests carry their names. What a named test proves does
  not need a line-by-line read of the diff;
- every unit is executed in a new session that knows why all of this is being done, and
  stops at points fixed in advance.

There is no "reviewer → coder" loop. Review findings go to you, and you decide what to
fix. In `dispatch` the worker answers them itself, once, with no second round.

There is no line limit anywhere. An early version had one, and it made the planner cut
one algorithm into two tasks along a word in the brief; the second task had to rebuild
the control flow of the first, and the code came out as two programs glued together.
Size is now limited by criteria and by the kind of work.

## Installation

```bash
claude plugin marketplace add cyhalothrin/stepwise
claude plugin install stepwise@stepwise
```

For development, give the path to a local clone instead of `cyhalothrin/stepwise`. The
plugin is then loaded in place: edits are visible after `/reload-plugins` or in a new
session, with no reinstall.

## Commands

Planning:

```
/stepwise:understand <description>  a question map without reading code → brief.md
/stepwise:validate <slug>           check against the code, kinds of work, patterns, decisions → validation.md
/stepwise:decompose <slug>          units, root decisions, contracts, essence criteria, order → plan.md, branch feature/<slug>
/stepwise:plan <slug> T1            the contract of one unit: what you approve, then parts, full criteria, stops → tasks/T1.md
```

The first three go one after another in one session. `plan` can run there too, or in
separate sessions, one per unit: it reads everything from files. What matters is not
the session but the role: `plan` writes the contract before an implementer exists, and
you approve it. The plan is on disk as a draft before you answer, so you can open the
file; it is committed after your "yes".

A task plan has two parts in one file. The first, "For approval", is what you read in
chat: the decisions with the simpler option that was considered, the data the unit
stores or sends, the load at production volume, where the plan departs from the unit's
card, and the questions the planner could not answer. The second, "For the worker", is
the complete instruction: design, files, details, the full criteria table, stops. It
stays in the file behind a link; nothing is dropped from it, and you can read it
whenever you want to.

Four questions decide where a choice of the planner goes. Would changing it change the
result that a user or another service sees, what is stored or sent, a contract between
units, or the load in production? One "yes" makes it a decision, and you see it. Four
"no" make it an implementation note for the worker. When the planner is not sure, it is
a decision. A decision that was already made in `validation.md` or among the root
decisions is not repeated, only referred to.

Before you see a plan, an agent with a fresh context checks the draft once, from the
files alone: that every edge case follows from an essence criterion, that no decision
hides among the implementation notes, that every fact about the code is true at the
line it names, that the contracts match `plan.md` and the neighbouring plans, and that
every essence criterion has a test. What was already agreed in an earlier step, and the
plan only follows, is not reported again. The planner corrects wrong facts and missing
rows itself, and a contract when it is plainly the draft that is wrong.
Anything that is a choice is moved into the part you approve. A mismatch that may have
to be fixed in a neighbouring plan becomes a question to you, and a change to that plan
goes through `replan`. You get one line with the counts. The agent does not judge style
or propose another design, and it is not run again on the corrected draft.

Before it settles the cut, `decompose` shows the **root decisions** and asks about them:
the choices that other work takes as given, so that a wrong one has to be put right far
from the place where it was made. It finds them by drafting the units and drawing who
relies on what, the systems and people outside the task included. For each choice it
supposes that the strongest other option turns out to be the right one, and asks what
would have to be redone. If nothing would, the choice is a detail.

You are asked only about the ones that nothing has settled: not the task, not the code,
not an earlier decision. Each is shown as the thing itself (a table with its key, a
formula, a list of fields) with who relies on it, the strongest alternative, its price in
ordinary use and one example. What the brief or the validation already settled is listed
in a line each, and so are the details people will notice. The whole picture, with a
diagram, is in `graph.md` while you answer. Your answer can change the cut; you are then
asked only about what is new. The root decisions and the diagram are written into
`plan.md`, change only through `replan`, and the units that own them are planned before
the rest.

The depth differs. Apart from the root decisions, `decompose` sees a unit as a closed
box: what it takes, what it returns, what it must do. It does not look inside and does
not cut inside. `plan` opens
the box: it reads the code in depth, decides which parts the unit consists of, and
distributes the criteria over the parts. If the box turns out too large, this is where
it shows, and you choose: stops within one session, or a split along a seam that is now
visible.

Unit sessions, one per task, parallel ones in separate worktrees:

```
/stepwise:run <slug> T1
```

The worker starts with a pre-flight check: it does not plan again, it checks that the
contract still matches the code and that the units it depends on are already merged.
This does not need plan mode: you approved the unit's plan in `plan`. If everything
matches, the worker says so in a couple of lines and starts right away. It asks only
when there is something to decide: the plan and the code disagree, or a dependency is
not merged yet. Then it builds the unit part by part: first the tests from the criteria,
with the names and expectations from the plan, then the code. At a planned stop it shows
a "criterion, test, result" table and the commits to read. At the end comes a review
with a fresh context, the findings retold to you, and three options: merge and clean up,
merge only, do not merge.

Or, in place of `decompose`, `plan` and `run`:

```
/stepwise:dispatch <slug>           the whole task planned, shown in one message, built after one "yes"
```

`dispatch` is for a task whose result you want to decide and whose construction you do
not need to follow. It runs the same `decompose`, `plan` and `run` that you would start by
hand, each unit in a subagent with a fresh context, and answers their questions in your
place. You see one message before any code: how the result will work, the root decisions
with their price, the questions it could not answer, and what it decided without you.
After your "yes" it builds and merges every unit.

It works on at most three units at once, so as not to use up your limits. Name another
number in the command (`/stepwise:dispatch <slug> 5 at once`), or in
`.claude/rules/stepwise.md` for the whole project.

Start it in a new session in the same folder, not in a new worktree: the brief and the
validation are not committed yet. It lasts for the whole task and reads everything from
files.

It comes back before the end when something you approved does not hold, when a new fact
opens a better way that would change it, or when another choice turns up that is yours.
It decides without you only when it can name what settles the choice: a line of a
document, a place in the code, or that every option gives you the same result. You
answer in the same chat; it brings the plans in line and goes on, with no `replan` to
type.

What went on without you is not lost. `message.md` keeps the message you approved and
your answers. The log keeps the rest for agents: what your answers changed, every
decision you were not asked about, with its options, what it rests on and why you were
not asked, and what got in the way of the work. You do not have to read it; see "Remarks
that outlive a task".

Each unit gets one review with a fresh context, and its worker decides what to fix; the
findings and the answers are in the unit's result file. The plans and the results are
the same files as on the manual path, so you can read them when something goes wrong,
and `status`, `replan` and `finish` work as usual. Run it again to continue a session
that ended, or with a remark to correct the result.

Back in the master session:

```
/stepwise:status <slug>             status table, merging the tasks that wait at review
/stepwise:replan <slug>             going through workers' notes and your remarks, plan changes with permission
/stepwise:finish <slug>             check of the whole, review of the whole, design doc, PR;
                                    add --keep-plans to leave the plan directory in place
/stepwise:retro [slug]              at any time: rules for the project, from the logs of its tasks
```

Only `understand` can trigger by itself, on phrases like "let's plan this". The other
commands are started only by you.

Messages and artifacts are written in the language you use.

## Criteria

This is specification by example: behaviour is said before code in the form "under these
conditions this happens, under those it does not".

| Level | Where | How many | Who |
|---|---|---|---|
| Criteria of the whole task | the brief | 3–7 | your own examples of "done" |
| Essence criteria of a unit | plan.md, the unit's card | 3–7 | proposed by the planner, corrected by you |
| Full criteria | the task plan | the essence word for word plus edge cases | edge cases are the planner's; each has a test name |

The form depends on what proves the result: examples where data alone is enough, "what
is included and what is not" where data is selected, a scenario where parts are
connected, an observable run where something starts or opens.

Criteria also test the cut itself. Each one belongs to exactly one unit: a criterion
that takes two units to check means the cut is wrong. More than seven essence criteria
on a unit raises the question whether it is two boxes.

The essence criteria are yours. The edge cases are written by the planner, and most of
them only make a boundary of an essence criterion explicit. Where a criterion leaves
the outcome open and the planner had to choose it, the choice is listed in the part of
the task plan you approve, with the alternative.

Expectations in tests come from the approved criteria. The worker does not change an
expectation in a test; if the code and a criterion disagree, it stops and asks.

## Stops

A planned stop is written in the task plan: "after part 2: criteria 3–6 are green". The
trigger is objective: the named tests passed. Not an amount of code and not a feeling.

Unplanned stops happen when the worker hits a boundary: the plan contradicts the code; a
file outside the boundaries is needed; a contract has to change; a criterion cannot be
met; it is writing logic no criterion covers; it wants to change an expectation in a
test; the unit needs code of another kind; a part turned up inside that the plan does
not have; a second attempt at the same fix failed; it is about to copy an existing block.

## Joining the parts

Units built apart fail where they meet, so the plan says after which unit the parts
first work together and what you run or open to see it. `decompose` proposes a way with
its reason, and you approve it with the plan:

- the path already runs, and every merged unit is seen in place;
- one thin case first: the first unit carries one simple case through all the parts for
  real, and the later units add the rest;
- joined by the last unit, when the units are few and what passes between them is plain;
- a way described by a skill for your stack.

Code that only holds the place of a later unit is listed in `plan.md` with the task that
removes it, and `finish` checks that none of it is left.

## Your language, framework and architecture

stepwise knows none of them. `validate` reads how your repository is built and which
kinds of work it has, and looks for skills that cover your stack: your own or a
companion of stepwise. It names them in `validation.md`, and the later steps load them
from there. Without any such skill stepwise works from the code alone.

## Branches

The trunk (`master`, or the branch you name when `decompose` asks) is never touched
directly. `decompose` creates `feature/<slug>`; artifacts are committed there, and the
task branches `stepwise/<slug>/T<n>` are merged into it on your word, or by `dispatch`
once a unit is verified. One feature branch goes to the trunk, through a PR in `finish`.

## Artifacts

```
docs/stepwise/<slug>/
  brief.md  validation.md  plan.md  tasks/T1.md  tasks/T1.result.md …  feedback/*.md
  message.md (only when dispatch was used)
docs/stepwise/<slug>.journal.jsonl (not in git)
```

Working material on the feature branch. Workers do not touch `plan.md`: they change only
the status in their own `tasks/T<n>.md`, write the result to `tasks/T<n>.result.md`
(what was done, deviations, unplanned stops, what to read line by line, what goes to the
log) and add files to `feedback/`, all on the branch of their task. Until that branch is
merged, the current status and notes are read from it. A note is closed when the journal
in `plan.md` has a line with its name and the decision. `finish` compiles the brief, the
decisions, the design and the criteria with their test names into one design document,
`docs/specs/<slug>.md`, and deletes the directory. With `--keep-plans` the directory
stays, marked as closed in the journal of `plan.md`.

Both places are defaults. To use others, name them in the project's `CLAUDE.md` or in a
file under `.claude/rules/`, for example: "stepwise keeps its working files in
`work/plans/<slug>/` and writes the design document to `docs/design/<slug>.md`".

## Remarks that outlive a task

Part of what you say during a task is true of the next one too. `replan` and `retro`
offer to write such remarks into the repository, so that you do not have to repeat them.
`retro` finds them in the logs, or takes one from you: `/stepwise:retro <your remark>`.
They go:

- about the project's code: into the project's rules under `.claude/rules/`;
- about how stepwise should run in this project: into `.claude/rules/stepwise.md`,
  which every step reads at its start;
- about the plugin itself: into `.claude/stepwise-feedback.md`, a plain list.

Some of these you never have to say. Every task leaves a log,
`docs/stepwise/<slug>.journal.jsonl`, one event a line, which stays when the plan
directory is deleted. `/stepwise:retro` has an agent read the logs of all the tasks and
offers up to five rules from them: a command that always fails and the way around it, a
question you always answer the same way, a decision you had to correct. The logs are not
in git and stay on your machine; what reaches the repository is the rules you said yes
to.

Nothing is written silently. Each remark is shown with its text, its file and its
scope, and is written only after your "yes" to that remark. The scope is narrow by
default, the part of the repository the remark came from, because in a monorepo the
rules of one service may contradict the rules of another. You can widen it when asked.
Nothing goes into session memory.

## Structure

```
plugin/
  .claude-plugin/plugin.json
  skills/{understand,validate,decompose,plan,run,dispatch,status,replan,finish,retro}/SKILL.md
  references/common.md        shared rules: units of attention, criteria, joining the parts, branches
  references/glossary.md      words that must mean the same to every agent; read by dispatch
```

## Where the ideas come from

- Splitting questions into "decisions" and "facts", the pattern catalog with
  "follow / don't": xobotyi/cc-foundry, the-blueprint.
- The "consumes / produces" contract block and frozen acceptance criteria:
  obra/superpowers, writing-plans.
- "We touch / we do not touch" boundaries of a task: gotalab/cc-sdd.
- No "reviewer → coder" loop: Anthropic best practices and superpowers issue 2112.
- Criteria before code and tests that carry their names: specification by example, BDD.
- One thin case through all the parts before the rest: tracer bullets, "The Pragmatic
  Programmer".
- Units of attention, no line limit: lessons from our own runs, where a line limit cut
  one algorithm into two tasks.
