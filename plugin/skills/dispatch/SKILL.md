---
name: dispatch
description: "The autonomous path of the stepwise workflow: runs the same decompose, plan and run that the user would start by hand, each unit in subagents with a fresh context, and stands in the user's place between them. Shows the user one message before any code (how the result will work, the root decisions with their price, the questions, what was decided for them) and builds everything after one yes. Comes back early when something the user approved does not hold, a new fact opens a better way that would change it, or another choice turns up that is theirs."
argument-hint: "<slug> [units at once] [remark]"
disable-model-invocation: true
---

# stepwise: dispatch

Read `${CLAUDE_PLUGIN_ROOT}/references/common.md` first, then `glossary.md` next to it.
`$ARGUMENTS` is the slug and sometimes more: how many units to work on at once, or a
remark when this is called again. Inputs: `brief.md` and `validation.md` in
`docs/stepwise/<slug>/`. Without them, name the missing file and its command.

You run the steps the user would otherwise start by hand: `decompose`, `plan`, `run`,
and `status` and `replan` when they are needed. The skills are used as they are, so the
files and the branches come out the same. The one difference is who answers their
questions: the user approves one message before any code, and the rest you answer
yourself.

Ask the user about what matters, and settle the rest yourself. Silence is not the goal:
a choice made for them without a word, which they would have made otherwise, costs a
rework. When you are not sure, ask; the glossary says what "not sure" means here.

## In place of the user

The skills are in `${CLAUDE_PLUGIN_ROOT}/skills/<name>/SKILL.md`. Where one of them asks
the user something, waits, or names the next command, this holds instead:

| Step | Its question | On this path |
|---|---|---|
| `decompose` | the root decisions; the cut; which branch is the trunk | not asked on its own: it goes into the one message, or you decide it. Until the answer an open root decision stands as you propose it, and the cut, the contracts and the plans are written on it |
| `plan` | stops or a split; "Do we approve the plan?" | the planner chooses and writes down why; the file stays a draft until the message is answered |
| `run` | small discrepancies before the start | the worker goes on and names them under "Deviations from the plan" |
| `plan`, `run` | something wrong in `plan.md`, found before the unit has a branch | it commits nothing and returns the text of the note. Before the yes you correct `plan.md`, have the plans it touches written again, and what touches something approved goes into the message. After the yes it is a note as in Step 3 |
| `run` | a planned stop; the look at the joined parts | it commits, records what was seen and goes on |
| `run` | "What do we fix?" after the review | as soon as the reviewer returns, the worker writes all the findings into its result file under **Review**, "none" included, and commits that before it changes any code. Then it decides each finding itself, once: fixes it or leaves it with a reason, and writes the answer next to it, in the commit of the fix when there is one. The fixes are not reviewed again |
| `run` | the branch already has the work of a worker that was cut off | before its own check the new worker commits or takes back what was left uncommitted and merges the feature branch into its own. When the result file has a **Review** section, it answers the findings that have no answer yet and asks for no second review. The cut-off goes under **For the log**, with the words that the deviations and stops before it are not known |
| `run` | a stop-and-ask trigger; a choice the plan does not have, when the worker is not sure of it in the sense of `references/glossary.md` under the plugin root: returning costs the user nothing; a finding whose fix changes a criterion or a contract, or concerns another unit | it stops, commits a note and returns to you |
| `run` | a choice the plan does not have, when the worker can name what settles it | it goes on and writes the choice into its result file under **Decided without asking**: the options, what settles it, why the user was not asked |
| `run` | what to do with the branch | it leaves the unit at `review` and returns to you |
| `status` | "Merge T2?" | you merge |
| `status` | a merge conflict | the worker merges the feature branch into its own, resolves the conflict there and verifies the unit again |
| `replan` | what to do about a note | you decide, or ask the user when Step 3 says so. A new scope or a standing remark is never yours to approve: name it in the closing message |

Start a step for a unit as a subagent with a fresh context. Tell it the slug and the
unit, and the full path of each file it reads before it starts: `common.md` and
`glossary.md` in `${CLAUDE_PLUGIN_ROOT}/references/`; the skill to follow; this file,
for the section "In place of the user"; `message.md`, once there is one, for what the
user answered; the lines of the log with `friction`. In a file read directly the
variables stay unfilled, so tell it as well that the plugin root is
`${CLAUDE_PLUGIN_ROOT}` and that the arguments are the slug and the unit. Add nothing
about the unit or the machine: what it needs is in the files, and what is missing there
is missing for everyone who reads them later.

Work on at most three units at once, planning and building counted together, unless the
user or `.claude/rules/stepwise.md` names another number. More of them use up the user's
limits before the task is done. A reviewer or a checker that a subagent starts for its
own unit is not counted.

This session lasts for the whole task, so keep it light. A subagent returns only what you
need to go on: the status, the path of the file it wrote, what has to change in
`plan.md`, the note if there is one, and its friction when it writes no result file. What
the step would show the user in chat is in the file already.

## What you write down

Two files keep what would otherwise be known to this session only. You alone write them,
when a thing happens and not from memory at the end.

**`docs/stepwise/<slug>/message.md`**: the message of Step 2 as the user got it, word for
word, and under it what they answered, in their words. Later messages that ask something,
the answers, and what the user says unasked go below, each with its date. Where two
places differ, the later one holds.

**The log**, `docs/stepwise/<slug>.journal.jsonl` (common.md, "The log"). When there is
none yet, start it with the friction from the results of the units that are already
built. A line is added for:

- every answer when it comes: `as_advised`; `left_to_agent`, when they gave the choice
  back; `changed`; `error`, when they showed that something you took for a fact is false;
- every decision the user was not asked about: those the Step 2 subagent sorted out of
  the questions, yours in Step 3, and those of the workers. Findings are among them:
  what a subagent found missing, unknown or readable in two ways and the user was not
  told, and a wrong fact in an approved document when nothing changes because of it. When
  you can name no `basis`, it is not a decision of yours: ask;
- every correction the user made unasked, one to a line of "Decided without you"
  included, with the decision it corrects; and every remark that holds beyond the task;
- friction, met by you or by a subagent, once for one obstacle.

Until the yes `message.md` is uncommitted, like the rest. After it, commit it before you
start a worker and before you wait for the user. The log is never committed.

## Step 1. Plan everything

Do `decompose` yourself, with `plan.md` on disk and uncommitted. Then have `plan` done
for every unit, in the **Order of planning**, at once where units wait for nothing from
each other. What a plan changes in `plan.md` (the names of a contract, a departure from
the card, temporary code) you write there when it comes back: the next plans read it.
Nothing is committed yet.

Run once, on the untouched code, the commands the units rely on: the build, the tests,
the generators. A tool that is missing, or whose output differs from what is committed,
is cheap to settle now and stops the work later. What fails and stays as it is goes into
the log as friction, so that nobody takes it for a failure of their own.

## Step 2. One message before code

Give all the plans, the approved documents, `message.md` when there is one and the log
to one more read-only subagent with a fresh context, with this section, the glossary and
"The log" of `common.md`. Whoever wrote a plan reads into it what they meant, and nobody
has yet looked at the plans together. It does three things.

**It walks through the running system**: the first start after the release, an ordinary
hour, a failure and a restart, what people do by hand. At each step it says how many
times a thing runs, how much it reads and how much it holds in memory, with the volumes
from the documents. A figure they do not have is named as unknown, not invented.

**It lists what the plans take for granted**: every statement they rest on that neither
the documents nor the code make, and every line they rely on that can be read in two
ways.

**It sorts** all of that, and every decision, departure, question and chosen edge case of
the plans. The user is asked when at least one of these holds:

- Neither the documents nor the code give the answer, and the options differ in a way
  the user or a consumer will notice: other data, other behaviour on a failure, another
  public contract, another load, something hard to take back.
- It changes, narrows or makes impossible what the user approved, or removes something
  that exists beyond what they approved.
- An approved decision turns out to have a price the documents do not name: load on the
  running system, repeated work, memory, a long first start. The user approved the
  decision, not its price. Give the number, and ask when there is a cheaper way.
- There is a better way to the goal than the approved one. Say what it gains and costs.
- Only the user knows the answer, or has to do something first.

A choice is decided without the user only when none of these holds and you can name what
settles it, as the glossary says under "Not sure". Return each as a `decision` line for
the log, ready to be added. An approved document settles a choice and not its price: the
condition about the price holds for approved decisions all the same.

Check what the subagent brings against the documents and the code, what it names as
settling a choice included. Everything it found missing, unknown or readable in two ways
ends in one of three places: the message, a correction in a plan, or the log as a
`decision`. Then write the message yourself:

> **How it will work.** <three to six sentences: what the system does afterwards, not
> which files change>
>
> **Root decisions.** <each as the thing itself: the table with its key, the formula,
> the message; under it the price where there is one>
>
> **Questions.** <each understandable without opening a plan: what this part does, what
> the situation is, the options with what each means for the user, your advice | none>
>
> **Decided without you.** <at most seven lines, only what the user might want to undo;
> what touches something approved, even slightly, comes first and is marked | none>
>
> **Units.** <their names in one line, and a link to `docs/stepwise/<slug>/`>
>
> Answer the questions and correct what is wrong. If the rest is right, I start.

An answer to all the questions with no objection to the rest is the yes. Write every
answer into `message.md`, the log and the plans, and where it replaces a line of `brief.md` or
`validation.md`, change that line too: later steps read them. A unit whose design it
changes goes through `plan` again. After a correction show only what changed because of
it, and start unless that raises a new question.

On the yes do what `decompose` does after its own ("After the yes"), with every task
file set to `planned` in the same commit.

A plan written later, for a new unit or a changed one, goes through this step too, but
the message comes only when it has something to ask. Without one, set the file to
`planned` and commit it with `plan.md`.

## Step 3. Build

Have `run` done for every unit whose dependencies are merged, each in a worktree of its
own, at once where the plan says they are parallel. When a worker returns:

- **At `review`**: read its result. Run the unit's verification yourself with the output
  sent to a file, look only at what failed, merge the branch as `status` does, with the
  lines for the log, those under **Decided without asking** included, and remove the
  worktree and the branch. After the unit named in **Joined after**, do what "To see it"
  says before you go on.
- **With a note**: this is `replan`. A subagent reads the note, the plans and the code
  and returns what it proposes and which conditions of Step 2 hold for it, if any. You
  decide, or ask the user; then it edits `plan.md`, the task files and, as in Step 2, a
  line of `brief.md` or `validation.md` that the answer replaces, and closes the note in
  the journal. One at a time, since they all edit `plan.md`. A unit whose design changes
  goes through `plan` again. Then tell the worker, and every other one whose unit the
  change touches, what `replan` says to tell it; a unit that has not taken the change in
  is not merged. A change to code that is already merged is a new unit.

The user is asked first, in this chat, whenever a condition of Step 2 holds for what
came up. Most often it is one of two:

- **Something they approved does not hold**: anything in the brief, in `validation.md` or
  in the message, an answer they gave, or what they approved on the manual path.
- **A new fact opens a better way that would change what they approved.** One that
  changes nothing approved, you just take. A preference with no new fact behind it is
  not a reason: that was settled in the message.

Write the question in the form of Step 2. Their answer is the yes that `replan` waits
for; they type no command. Only the unit it concerns and those that depend on it wait.

## Step 4. Close

When every unit is `done`, run the verification of the whole task from `plan.md`. What
fails here, or at the look after **Joined after**, is a note: handle it as in Step 3.
Then end with one message:

> **Built.** <what works now, and how to see it>
> **Changed on the way.** <what differs from the message you approved, with the answer
> it rests on; criteria that changed after the code was begun | nothing>
> **Left as it is.** <review findings that were not fixed and that the user may want to
> be | none>
> **Not checked.** <what no test and no run has shown | nothing>
>
> Next is `/stepwise:finish <slug>`, best in a new session. The plans, the results and
> the reviews of the units are in `docs/stepwise/<slug>/tasks/`.

## Called again, or compacted

Everything this session has to know is in the files: the plans, the statuses, the notes,
the journal, `message.md`, the log. When its context was compacted, read `common.md` and the
glossary again and go on from the files, not from memory; the workers that are still
running are yours.

When the user calls you again, a `plan.md` that is not committed on the feature branch
never got the yes: plan the units that have no task file and go to Step 2.

Otherwise settle the open notes first, those on unmerged branches included (`status` says
how to find them). Then build the units that are not `done`, the ones that `replan` or
`finish` added among them:

- no task file, `draft` or `needs_replan`: planned first;
- `in_progress`: ask whether the user has it open in a `run` of their own. If not, it goes
  on in the worktree that holds its branch;
- `review`: verified and merged. When its result has no **Review** section, the user built
  it with `run`: ask first.

A remark in the arguments is a note from the user: handle it as `replan` does.
