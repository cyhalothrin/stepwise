# Decision history

Every change in how the plugin behaves is recorded here with the reason for it.
`.claude/rules/design-decisions.md` repeats only the decisions that are an absence,
something the plugin deliberately does not do. Everything else is here and in the
skills.

Entries are numbered in the order they were recorded and are never deleted. A decision
that no longer holds keeps its entry and its status changes.

The line under each title gives the status, where the decision is in the plugin, and
the date it was recorded.

- `accepted`: agreed with the maintainer.
- `proposed`: written down, not agreed yet. It may be dropped.
- `superseded by D<n>`: replaced by a later entry.
- `dropped`: turned down or removed, with nothing in its place.

The repository is public. A reason describes the failure in general terms: it has no
names of projects, tasks, tables or functions, no figures and no quotes from real runs.

## D1. No reviewer → coder loop

accepted · in the plugin as of 0.4.2 · recorded 2026-12-21 · narrowed by D19 for `dispatch`

**Decision.** Review findings go to the user, who picks what to fix. No step sends a
reviewer's findings back to a worker by itself.

**Replaces.** Nothing.

**Why.** A reviewer told to find gaps finds some in sound code, and chasing them
produces hacks.

**Cost.** The user reads every finding.

## D2. No line counts

accepted · in the plugin as of 0.4.2 · recorded 2026-12-21

**Decision.** No step uses a number of lines as a limit, a target or an estimate.

**Replaces.** A line cap in an early version.

**Why.** The cap made the planner cut one algorithm into two tasks.

**Cost.** Nothing bounds the size of a unit or of a plan except the rules about what a
unit is and which sections a document has.

## D3. No automatic advance to the next step

accepted · in the plugin as of 0.4.2 · recorded 2026-12-21 · narrowed by D19 for `dispatch`

**Decision.** Every step ends with a question to the user, and the user types the
command for the next step.

**Replaces.** Nothing.

**Why.** A wrong direction then costs one message instead of a finished step built on
it.

**Cost.** One command and one approval per step and per unit, with the same weight for
a risky unit and a trivial one.

## D4. Workers never edit `plan.md`

accepted · in the plugin as of 0.4.2 · recorded 2026-12-21

**Decision.** A worker changes the status in its own `tasks/T<n>.md`, writes its own
`tasks/T<n>.result.md` and adds files under `feedback/`. It does not touch `plan.md`.

**Replaces.** Nothing.

**Why.** Units run in parallel on separate branches, and a file edited by all of them
would conflict at every merge.

**Cost.** What a worker learns reaches the plan only through a note and `replan`.

## D5. Approved criteria change only through `replan`

accepted · in the plugin as of 0.4.2 · recorded 2026-12-21 · narrowed by D19 for `dispatch`

**Decision.** A worker who thinks an approved criterion is wrong stops and asks. The
criterion changes in `replan`, with the user's answer.

**Replaces.** Nothing.

**Why.** A worker who could adjust criteria would fit the expectations to the code.

**Cost.** A wrong criterion stops the unit until the user answers.

## D6. Root decisions are shown before the cut

superseded by D20 · in the plugin since 0.5.0 · recorded 2026-12-21

**Decision.** `decompose` begins by finding the root decisions of the task and shows
them in a short message of their own, with its own approval, before it proposes any
unit.

A decision is a root decision when changing it would change two or more units, change
another service, or cannot be undone. The places to look: anything that is stored,
anything that crosses the service boundary, money rules and formulas, algorithms whose
cost grows with the data, irreversible steps.

Each one is shown concretely: a table sketch with its key, a formula, a list of fields.
It comes with one example on data, the simpler option that was considered, and where
the decision came from. An algorithm also comes with the production volume, which the
user is asked for when it is not known.

Root decisions are a section of `plan.md` and change only through `replan`. Unit plans
refer to them and do not restate them. Units that own a root decision are planned
first, right after the skeleton, which fixes the names. A planner or a worker who finds
a new root decision, or finds one wrong, stops and writes a note. When a task has no
root decisions, `decompose` says so in one line and asks nothing.

**Replaces.** It narrows the rule that `decompose` treats every unit as a closed box.
Along the root decisions it now reads the code in depth.

**Why.** The data model of a task first appeared inside the plan of a late unit, after
the earlier units had been planned around a different assumption. The user expected to
see the model before any unit was planned and would have caught the problem there.

**Cost.** One more approval in `decompose`, and `decompose` reads more code. A root
decision can still turn out wrong later; that is a `replan`.

## D7. Essence criteria are the user's, edge cases are the planner's

accepted · in the plugin since 0.5.0 · recorded 2026-12-21

**Decision.** Essence criteria come from the unit card and belong to the user. The
planner adds edge cases. The worker changes neither. An edge case that does not follow
from an essence criterion is shown to the user as a choice the planner made, together
with the alternative.

An edge case follows from an essence criterion when the criterion already settles its
outcome. One that belongs to no essence criterion is dropped, or shown as a choice when
the unit cannot work without it. One that contradicts or narrows an essence criterion
is not an edge case.

**Replaces.** It rewords "expectations come from the user" in the shared rules. That
sentence is true of essence criteria only.

**Why.** Most rows of a criteria table were written by the planner. The user approved
them in bulk and could not tell which rows carried a choice.

**Cost.** The planner has to sort every edge case, and a wrongly sorted one hides a
choice. D10 checks for this.

## D8. A task plan has two parts, and the user approves the first

accepted · in the plugin since 0.5.0 · recorded 2026-12-21

**Decision.** `tasks/T<n>.md` has two parts in one file.

- "For approval": Decisions, Data, Load, Criteria (the essence criteria by reference
  and the planner's choices among edge cases), Departures from the card, Questions.
- "For the worker": Design, Files, Details, Implementation notes, Contracts, Acceptance
  criteria, Stops, Verification, Boundaries.

Chat shows the first part and a link to the file. Nothing is removed from the file, and
the user can read the second part at any time.

A departure from the card is a boundary, a shared file or a relation to other code that
turned out different. On the yes `plan` makes the same change in the unit's card and
adds a journal line. An essence criterion or a contract is never a departure: a wrong
one still goes through a note and `replan`.

**Replaces.** Showing the whole plan in chat for approval.

**Why.** One document served two readers: the user who approves and the worker who
needs complete instructions. It grew to the size the worker needs. The user's remarks
fell on a few kinds of content (decisions, data definitions, criteria, contracts), and
the costliest corrections still came after approval.

**Cost.** The second part is approved unread, on trust in D9 and D10. This shortens
what the user reads by the choice of sections and sets no number, so D2 stands.

## D9. Four questions separate a decision from an implementation note

accepted · in the plugin since 0.5.0 · recorded 2026-12-21

**Decision.** An item of a task plan is a decision when changing it would change any of
these:

1. the result that a user or another service sees;
2. what is stored or sent;
3. the contract between units, or the unit card;
4. the load in production.

One yes puts the item under Decisions, in the part the user approves. Four noes put it
under Implementation notes, in the worker's part. When the planner is unsure, it is a
decision. An item that only restates a decision of `validation.md`, a root decision or
the unit card becomes a reference to it. The design document that `finish` writes takes
its decisions from the task plans too.

**Replaces.** Nothing. The Decisions section had no rule for what belongs in it.

**Why.** Decisions lists mixed the few items the user had to weigh with local
implementation choices and with restated upstream decisions, so the few were hard to
find.

**Cost.** The sorting is the planner's judgment, and a wrong answer hides a decision
from the user. D10 checks for this.

## D10. A fresh-context check before the plan is shown

accepted · in the plugin since 0.5.0 · recorded 2026-12-21

**Decision.** Before the user sees a task plan, the planner gives the draft to an agent
with a fresh context. The agent gets the unit card, the Contracts of `plan.md`, the
Decisions and Facts of `validation.md`, the draft, the plans of neighbouring units and
the code. It does not get the planner's conversation.

It checks five things:

1. Every edge case follows from an essence criterion: it does not contradict one,
   narrow one, or belong to none.
2. No decision by the four questions of D9 sits among the implementation notes.
3. Every fact about the code names a file and a line and is true there. A fact taken
   from a mock-up, a neighbour's plan or an unverified line of `validation.md` does not
   count.
4. Contracts match `plan.md` and the plans of neighbouring units.
5. Every essence criterion has a row with a test and an expected result, and every
   departure from the card is named.

A finding is a check number, a place and the evidence. Without evidence it is not a
finding. The agent does not judge style, names, or whether another design would be
better.

The planner fixes wrong facts, contract mismatches and coverage gaps itself (for
contract mismatches D14 narrows this). Choices and hidden decisions go into the part
the user approves. There is one pass. The user sees one line with the counts. A finding
the planner does not agree with is left as it is and named in that line. When no
subagent is available, the line says that the plan was not checked; the planner does
not check its own draft in its place.

**Replaces.** Nothing.

**Why.** Plans stated facts about the code that came from a mock-up or from another
plan and were not true, and contract fields differed between the plans of neighbouring
units. The user was the only check and caught these only by reading everything. With D8
the user no longer reads the worker's part, so something else has to.

**Cost.** One subagent per plan, and a wait before each plan is shown. One pass and no
unasked fix of a choice keep this inside D1.

## D11. A plan draft is on disk before the approval and committed after it

accepted · in the plugin since 0.5.0 · recorded 2026-12-21

**Decision.** `plan` writes `tasks/T<n>.md` before it asks for approval, with the new
status `draft`. On the yes the status becomes `planned` and the file is committed. A
draft is never committed, `run` does not start from one, and a draft left by a session
that ended before the yes is rewritten by the next `plan`.

**Replaces.** Writing the file only after the yes.

**Why.** Until the yes the plan existed only in chat. It could not be opened in an
editor, linked from a message or handed to the checking agent of D10, and a long
session could lose it.

**Cost.** An unapproved draft stays in the working tree when a session is dropped
before the yes. Task files have one more status that every reader has to know.

## D12. Remarks are stored in the repository, through a gate

accepted · in the plugin since 0.5.0 · recorded 2026-12-21

**Decision.** A remark that should outlive the run is written into `.claude/rules` of
the user's project, not into session memory. `finish` and `replan` collect them.

Each remark is shown with its text, its file and its scope, and is written only after a
yes, separately for each. The default scope is narrow: the part of the repository whose
files raised the remark. The user may widen it at the gate.

There are three kinds:

- about the project's code: into the project's own rules under `.claude/rules/`;
- about how the plugin should work in this project: into `.claude/rules/stepwise.md`,
  which every step reads explicitly at its start;
- about the plugin itself: into `.claude/stepwise-feedback.md`, a plain list that no
  step reads.

In `finish` the retrospective moved before the design document and the pull request,
so that approved rules are committed before the PR is opened.

**Replaces.** The rule in `finish` that the retrospective goes to memory and that "the
repository is not the place for it".

**Why.** A run left nothing behind: the plan directory is deleted, and memory belongs to
one machine. The same remark had to be made again in the next task. The scope is narrow
by default because in a monorepo the rules of one service can contradict the rules of
another.

**Cost.** One question per remark. Steps have to read the plugin's rules file
explicitly, because a path-scoped rule is not loaded when a file is read through the
shell. Remarks made at the gate of `plan` in another session reach `finish` only if
they left a trace in a note, the journal or a task result.

## D13. The plugin does not own code architecture

accepted · holds now, a rule for development · recorded 2026-12-21

**Decision.** Layout, naming and layering come from the existing code or from another
skill or plugin that the project uses for architecture. The plugin adds no checks of
its own for them.

**Replaces.** Nothing.

**Why.** A proposal to have the plugin watch package layout in the first skeleton code
was turned down. That is not this plugin's job: it follows what the code already has,
or what the project's architecture skill says.

**Cost.** A layout mistake in generated code is caught by the project's own rules or in
review, not by the plugin.

## D14. A contract mismatch is corrected in the draft only when the draft is wrong

accepted · in the plugin since 0.5.0 · recorded 2026-12-22

**Decision.** This narrows D10 in two places.

- The planner corrects a mismatched contract itself only when `plan.md` settles the
  point and the draft is what is wrong, or when the draft only misquotes the
  neighbour's plan. When the neighbour's plan would have to change, or either side
  could, the mismatch goes under "Questions" with a recommendation. A change to the
  neighbour's plan goes through a note and `replan`; `plan` does not edit it.
- What `validation.md`, a root decision, the card or the Contracts of `plan.md` already
  settles, and the draft only follows, is not a finding under checks 1, 2 and 5. A place
  where the draft narrows, extends or contradicts it still is.

**Replaces.** The rule of D10 that the planner fixes every contract mismatch in its own
draft.

**Why.** The checking agent was tried on task plans of a finished run, in the state they
had before their known errors were corrected. It found most of those errors, but some
contract mismatches had no single right answer: in one the neighbour's plan was wrong,
in another both plans could change and the choice decided what is stored. Fitting the
draft to the neighbour would have settled these without the user. The agent also
reported choices that were already agreed upstream, and moving them into the part for
approval would have asked the user about them twice.

**Cost.** Sometimes one more question before a plan is approved. The agent may take
something for settled that the draft in fact changed slightly.

## D15. `finish` can keep the plan directory

accepted · in the plugin since 0.5.0 · recorded 2026-12-23

**Decision.** With `--keep-plans`, `finish` writes the design document as usual but does
not delete the plan directory. It adds a closing line to the journal of `plan.md`, and
that line is what makes a directory finished for every other step. Without the flag the
directory is deleted, as before.

**Replaces.** The rule that `finish` always deletes the plan directory. "Unfinished"
directory, used to pick a task when no slug is given, had no definition.

**Why.** The working plans can be needed after the task, for example to study how a run
went, and they had to be dug out of the git history. A kept directory without a mark
looks the same as one that `finish` has not reached yet.

**Cost.** Kept plans reach the trunk with the PR and are not updated afterwards. When
`finish` stops because of new units, the flag has to be given again on the next call.

## D16. Fixed default places for the files, changed only by the project's instructions

accepted · in the plugin since 0.5.0 · recorded 2026-12-23

**Decision.** Working files live in `docs/stepwise/<slug>/`, the design document in
`docs/specs/<slug>.md`. Another place is used only when the project's `CLAUDE.md` or a
file under `.claude/rules/` names it explicitly.

**Replaces.** `docs/plans/<slug>/` for the working files. For the design document, the
search for a place where the project already keeps such documents, with
`docs/design/<slug>.md` as the fallback and a question when two places fit.

**Why.** The maintainer wants the places to be predictable. A search gives a different
answer in every project, and the user learns the place only when `finish` proposes it.

**Cost.** A project that keeps design documents elsewhere has to say so once in its
instructions, or it gets a second place for them. A task started in `docs/plans/` by an
earlier version has to be moved by hand.

## D17. The core names no language, framework or architecture

accepted · in the plugin since 0.6.0 · recorded 2026-12-23

**Decision.** The skills and `common.md` contain no terms of one architecture, no file
names or commands of one language and no tools of one ecosystem. Kinds of work are told
apart by what proves their result: examples on data, examples against the engine that
executes the code, what passes the border with another system, a scenario of connected
parts, a run the user can watch. A criterion is proven by a named test, or by the check
its row names where the project has no test for such a thing; `run` accepts both.

What is specific to a stack lives in skills: the project's own, or a companion plugin
that depends on stepwise. `validate` finds those that apply and names them in
`validation.md`; the later steps load them from there. stepwise does not know which
companions exist and works without any.

**Replaces.** Kinds of work, criteria, contracts and examples written in the terms of a
hexagonal Go service: pure core, port, adapter, repository, application shell, table
tests.

**Why.** The only example in a prompt becomes its template. In a project of another
shape the plan is pulled towards layers that the project does not have. A rule that a
consumer declares a small interface for its dependency also prescribed an architecture,
against D13.

**Cost.** The rules of the core are more abstract, and the planner has to translate them
into the terms of the project. Without a companion a Go service gets less specific
advice than before. A companion can fall behind the core, since it refers to the core's
sections by name.

## D18. No required way of joining the parts

accepted · in the plugin since 0.6.0 · recorded 2026-12-23

**Decision.** `plan.md` says after which unit the parts first work together and what the
user runs or opens to see it. The way is proposed by `decompose` and approved with the
plan: the path already runs, one thin case first, joined by the last unit, or a way
described by a skill for the stack. A skeleton on stubs can be one of those.

`plan.md` lists the temporary code, each piece with the task that removes it.

This changes the order of planning in D6, which began with the skeleton: a plan is
written after the plans it takes a definition or a name from. The plan of the unit that
first writes a contract in code fixes its names and writes them into `plan.md`.

**Replaces.** The rule that a new path starts with a skeleton, with a stub file in place
of every unit. It had been in the plugin without an entry here.

**Why.** The rule was never asked for; it came with a generated text and stayed. It
carries over badly: replacing a stub file without touching its callers works where files
of one package are interchangeable, and fails where code is imported by file name. A
skeleton also proves the wiring and not the contracts: a stub returns whatever its
author imagined, so a contract that cannot be met by the real data passes it. One real
case fails on such a contract in the first unit.

**Cost.** With one thin case first, the first unit is larger and mixes kinds of work, and
fewer units can run in parallel until it is merged. The planner has one more choice to
make and the user one more thing to approve.

## D19. `dispatch`: the same steps, run in the user's place

accepted · in the plugin since 0.7.0 · recorded 2026-12-28

**Decision.** After `validate` the user takes one of two paths. The manual one stays as it
was. `dispatch` runs the same `decompose`, `plan` and `run`, each unit in subagents with a
fresh context, and answers their questions in the user's place. The user approves one
message before any code: how the result will work, the root decisions with their price,
the questions, what was decided without them. After that they are asked when the same
conditions hold for something that came up in the code, most often when something
approved does not hold, or a new fact opens a better way that would change it.

A choice is made without them only when the agent can name what settles it: a line of a
document that reads only one way, a place in the code, or that every option gives the
user the same result. "How sure are you" is not the test: an agent has no gauge to read
it from, and it does not feel unsure about what it assumed without noticing. A named
source can be checked. For the choices nobody noticed, a subagent that did not write the
plans lists what they take for granted before anything is sorted. The definition of "not
sure" is in `references/glossary.md`, and for now only `dispatch` refers to it.

The skills themselves are not changed for this. One table in `dispatch` says what stands
in place of each of their questions. In particular the worker answers the findings of its
one review itself, by a fix or by a reason to leave it, and records both; there is no
second round. At most three units are worked on at once unless the user names another
number: parallel subagents spend the usage limits together.

**Replaces.** For this path only: D3 (a yes and a command for every step), D1 (every
finding goes to the user) and the part of D5 that sends every change of a criterion
through a `replan` the user starts. On the manual path all three hold.

**Why.** On the manual path the approvals of the cut, the plans and the units take most
of the user's attention, and most of them end in a plain yes. What the user does change
is mostly a decision whose price nobody named, so the message has to name it. In reviews
the user mostly takes the worker's own proposal. The reason for D1 was the loop, where
each round finds something new in sound text; one round does not have it.

A separate description of the autonomous work was drafted and dropped: it repeated the
skills in other words, lost some of their checks, and would have drifted away from them.

**Cost.** A wrong choice inside a unit is seen only in `finish`, or by whoever opens the
files. Nobody checks the fixes made after the review except the tests. Correcting a root
decision in the message means planning again the units built on it. The plans cost as
much to write as before, although the user does not read them. One session lasts for the
whole task, and on a large one its context is compacted on the way; what it needs is
kept in the files for that reason. A new question to the user in one of the skills needs
its row in the table, or a subagent will stop on it.

## D20. Root decisions are found by who relies on what

accepted · in the plugin since 0.7.0 · recorded 2026-12-29

**Decision.** `decompose` drafts the units first, each as one promise the others can rely
on. Then it draws who relies on what, with the systems and people outside the task and
what piles up in use, and writes on each arrow a real value and what is assumed about it.
The root decisions are found on that graph and shown before the cut is settled.

A choice is a root decision when it passes one test: suppose the strongest other option
turns out to be the right one after the work is finished, and name what has to be redone,
or cannot be put right, besides the place where the choice lives. If nothing can be
named, it is a detail. The subject of the choice decides nothing, and there is no list of
subjects to look through.

What settles a choice decides only whether the user is asked: the task or the code,
another root decision, a line of the brief or the validation, or nothing. An assumption
nobody has confirmed counts as settled by nothing. The user sees the units, the open
decisions in full, the settled ones and the noticeable details in a line each. The rest
is in `graph.md`, which exists until `plan.md` is written and leaves its diagram there.

A decision is shown with who relies on it, the strongest alternative and its price in
ordinary use, besides the thing itself, an example and the source. The kind of the
decision is no longer named.

After the answers the cut is settled: units are redrawn where an answer changed what they
rely on, only new decisions are asked about, every decision gets one owner, and the
contracts are written once nothing waits for an answer. An assumption belongs to the first
unit that breaks when it is false, and its plan says how it is checked before the code.
What stays as it is belongs to the unit that could break it. A contract also names what
the consumer assumes.

What D6 said about the rest stands: the decisions are shown as the thing itself, live in
`plan.md` under numbers, change only through `replan`, and stop a planner or a worker who
finds one wrong. The order of planning is the one in D18.

**Replaces.** D6: the five places to look, the definition by the number of units changed,
the field with the kind, and the rule that the decisions are shown before any unit is
proposed.

**Why.** A decision outside the list was not looked for, and every missed one would have
added a place to it, with no end: each project stores and sends something else. The count
of units needed a cut that did not exist yet. Only an algorithm came with its volume,
while what the user changes is mostly a decision whose price nobody named. Nothing asked
for the assumptions about other systems, which nobody had chosen and so nobody showed.

**Cost.** The first message of `decompose` is longer, and the user reads it before the
units are final. An answer that adds a unit brings a second question. The test relies on
the agent naming the strongest alternative honestly: a weak one turns a root decision into
a detail. The candidates left as details are listed in `graph.md` with the reason, and
that list is gone once `plan.md` is written.

## D21. Every task leaves a log for agents

accepted · in the plugin since 0.8.0 · recorded 2026-12-30

**Decision.** `docs/stepwise/<slug>.journal.jsonl` keeps one event a line: the answers
of the user and what each changed; every decision they were not asked about, with its
options, what it rests on and why they were not asked; their corrections, each with the
decision it corrects; friction (what cost work and is not about the task, with the way
around it), and the deviations, stops, review findings and notes of the units.

A worker puts what it knows into its result file, and whoever merges the unit adds the
lines: from a worktree a session cannot be counted on to write to the main checkout.
`dispatch` adds what only its session knows. One event is one line, whoever comes to it
first.

The log lies outside the plan directory, and `finish` does not delete it. It is not in
git: it stays in the main checkout, hidden by a `.gitignore` next to it that hides
itself as well, so that nothing of the project's own is edited for it. It is not meant
for the user, and no message shows it.

`dispatch` also keeps `message.md` in the plan directory: the message the user approved
and their answers, word for word. On its path the worker commits the findings of its
review before it fixes anything, and a worker that takes over a unit does not ask for a
second review.

Nothing counts the lines or changes its behaviour because of them.

**Replaces.** Nothing. It adds to D19.

**Why.** With the approvals gone, so was the trace of what was decided without the user.
What they approve in the message binds every later step, and the message itself was only
in the chat: a session that went on after a break could not know what it had said. A
finding could reach the main session and go no further, with nothing to show that it had
been dropped. A review was lost when its worker was cut off, and the unit was reviewed
again, against D1. What the session learned about the machine was passed on by hand in
the prompts of the workers and was gone after the task.

The log is JSON lines because its reader is an agent: a line is added without reading
the file, a broken line spoils only itself, and the logs of all the tasks are searched
at once. It is not under `.claude/`, where every write asks for permission. It is not in
git because it is raw material with the user's words in it, and colleagues need the rule
and not the way to it. The message is a file of its own, in git: it is long, the steps
read it whole, and a session on another machine cannot go on without it.

An early draft asked, for a decision, which reason to ask came closest and why it did
not hold. Every line then had such a reason, plausible and made for the line. The plain
reason is asked for instead.

**Cost.** The logs belong to one machine: a new clone starts without them, and two
people on one project each have their own. More to do for a session that has to stay
light. The reason for a decision is the one the agent gives itself, and a choice it did
not notice as a choice is not in the log. On the manual path the log has what the
results and the notes say, and not what the user corrected while a plan was being
approved.

## D22. Looking for rules is a command of its own

accepted · in the plugin since 0.8.0 · recorded 2026-12-30

**Decision.** `/stepwise:retro` reads the logs of all the tasks of the project through a
subagent and offers at most five rules, each through its own yes. It stands outside the
pipeline and is started when the user wants it. The rules are left uncommitted until
they ask.

`finish` no longer looks back at the cut and collects no remarks: it checks the whole,
has it reviewed, writes the design document and opens the PR. `replan` collects remarks
as before.

A rule that gets round a fault of the plugin is a rule of the project, in
`.claude/rules/stepwise.md`; the list of remarks on the plugin is left for what no such
rule can help. A line of the project's rules settles a choice in the sense of the
glossary, so a question the user always answers the same way can stop being asked.

**Replaces.** The part of D12 that has `finish` collect standing remarks and commit the
approved ones before the PR. The gate, the scope and the places of D12 stay.

**Why.** `finish` was the longest step to read, and the look back stood between the user
and the PR. It saw one task, and one task seldom shows what is a rule: a question that
never changes anything and an obstacle that keeps coming back are seen over several.

**Cost.** One more command, which the user has to remember; `finish` names it at its
end. The rules no longer reach the trunk with the PR of the task they come from. A
remark the user makes in the chat of `finish` is not collected, unless they give it to
`retro`.
