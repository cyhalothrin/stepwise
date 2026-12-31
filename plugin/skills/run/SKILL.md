---
name: run
description: "Worker step of the stepwise workflow, run in a fresh session: load one unit's contract from docs/stepwise/<slug>/tasks/T<n>.md, check it against the current code before touching anything, build the unit part by part, stopping at the planned points when the named criteria are green, relay review findings to the user, close with a criterion-to-test summary and merge into the feature branch from the worktree on request. Stops and asks on any deviation from the plan."
argument-hint: "<slug> T<n>"
disable-model-invocation: true
---

# stepwise: run

Read `${CLAUDE_PLUGIN_ROOT}/references/common.md` first.

You start with an empty context. That is the point: you cannot be carried away by a
long history. Do not try to recover the planning conversation; the files are the
contract. If the user pasted extra instructions that contradict the task file, point
at the contradiction and ask which governs.

`$ARGUMENTS` is `<slug> T<n>`. Without both, ask and stop.

## What governs your work

The criteria. The task plan lists them with the test that proves each, grouped by the
parts of the unit, with the points where you stop. Your job is to make exactly those
tests pass with code that reads as if it was written in one sitting. There is no
budget of lines and no target size: write the error checks, the comments and the blank
lines the code needs. What you may not do is write behaviour no criterion asks for, or
change what a criterion expects.

## Step 1. Load the contract

Steps 1 and 2 only read: no file is written and no branch is created until the check
of Step 2 is out. Do not enter plan mode for this. The unit's plan was approved in
`plan`; a second plan here has nothing to say except "see `tasks/T<n>.md`".

The plan files live on the feature branch. A fresh worktree often starts from the
trunk or from a branch the app made, and does not have them. When
`docs/stepwise/<slug>/` is not in the checkout, read the files with
`git show feature/<slug>:docs/stepwise/<slug>/<file>` (take the base from the user's
message or from `git branch --list 'feature/*'`); they arrive in the working tree
when you create the task branch in Step 3.

1. `docs/stepwise/<slug>/plan.md`: the **Context for the worker**, the **Branches** line,
   your row in the **Tasks** table (what the unit depends on), your unit's card under
   **Units**, the **Root decisions** the card names, **Joining the parts**, and the
   **Contracts** section. Skip the rest.
2. `docs/stepwise/<slug>/tasks/T<n>.md` in full, both parts. "For approval" holds what
   the user decided, "For the worker" what was written for you; both bind you.
3. `docs/stepwise/<slug>/validation.md`: only the **Decisions** section and the line
   **Skills** under **Kinds of work**; load the skills it names.
4. Every file named in the task's **Files** table, plus the definitions of every type
   and function the unit consumes. Never build on a signature you have not read in
   this session.

If the task branch already exists, the status on it is the current one. If `status`
is not `planned` or `in_progress`, stop and say what it is. A `done` task
is not redone; a `needs_replan` task waits for the master session; a `draft` was never
approved and waits for `/stepwise:plan`.

**Settle the base now.** The `base` in the task file was written with the plan, before
anything was merged; what the branch must start from depends on today. For every task
in your "Depends on", read its status where the current copy is (common.md: the tip of
its branch while that branch is unmerged, the feature branch otherwise):

- **Merged into the feature branch**, status `done` there: nothing to do. When this
  holds for all of them, the base is the feature branch.
- **Not merged, at `review`**: the base is that task's branch. The check asks about it
  (Step 2): the unit will stand on code the user has not accepted yet.
- **Anything else** (`draft`, `planned`, `in_progress`, `needs_replan`, no plan yet), or two
  dependencies unmerged at once: stop. Name the task that is not ready and say that
  this one starts when it is merged, or at least at `review`.

## Step 2. Check the plan against the code

This is a pre-flight check, not a second planning. The plan was written against code
that may have moved. Write the check in chat as ordinary markdown. It holds only what
the task file could not know when it was written: today's base, the state of the
dependencies, and where the plan and the code disagree. Do not restate the parts, the
criteria or the stops; the user approved them in `plan`.

> **T3 "<name>"** · branch `stepwise/<slug>/T3` from `<base>`
>
> **Dependencies.** <merged | T2 is at `review`, not merged: building from `stepwise/<slug>/T2`>
>
> **The plan matches the code.** | **Discrepancies:**
> - <the plan expects X, the code has Y, I propose Z>

"Discrepancies" also covers the plan contradicting itself (a design note that cannot
work as written, a criterion no part can satisfy): say what is wrong and what you
propose instead.

What follows depends on what the check found:

- **Nothing to decide** (the plan matches the code, every dependency is merged): print
  the check and go straight to Step 3. The user's command was the yes to start this
  unit; a question with nothing to decide only teaches them to click through.
- **A dependency at `review`, not merged**: end the check with "Build from the unmerged T2?"
  and wait.
- **Small discrepancies** (a renamed helper, a moved file): say what you will do
  instead, end with "Shall I start like this?" and wait.
- **A discrepancy that changes the approach or the acceptance criteria**: not yours to
  resolve, and the unit does not start. The task branch does not exist yet, so put the
  text of the note (format below) into the check and end with "Shall I write the note?".
  After the yes, do not create the task branch. Find the main checkout
  (`git worktree list`, its first line). When it is on `feature/<slug>` and clean,
  write the note under `<main>/docs/stepwise/<slug>/feedback/` and commit it there with
  `git -C <main>`. When it is not, print the note in chat as ordinary markdown and tell
  the user to bring it to the master session. Either way stop and point to
  `/stepwise:replan <slug>`: the task still has no branch, so `replan` is free to send
  it back to `plan`.

## Step 3. Build, part by part

- Create the branch from the base settled in Step 1 if it does not exist; set
  `status: in_progress` in the task file and commit that with the first change.
- Work in the order of the parts in **Design**. For each part: write its tests
  from the criteria first, with the names and expected results the plan gives; then
  the code that makes them pass. Seeing a test fail before it passes is how you know
  it tests something.
- One logical change per commit. Refactor and behavior change never share a commit: a
  diff that does both cannot be reviewed or bisected. The user reads by commits, so a
  commit is one function or one cohesive group with its tests, and it builds green.
- Stay inside **Boundaries**, and inside the unit's kind of work: rules that are proven
  on data alone do not begin to read storage, the network or the clock.
- Follow the project's own skills and rules for the language; they load on their own.
- Keep the plan's names and signatures. If a better name occurs to you, mention it in
  the summary; do not rename what other units consume.
- **Replacing temporary code**: when the plan says the unit replaces temporary code of
  an earlier one, remove it whole and put the real thing in its place the way "Details"
  say. Do not edit it into the real thing, and do not leave both.
- **Tests never rely on temporary code.** A test stands in for a neighbour the way the
  project's rules say.
- Mark deliberate shortcuts with a comment `TODO(T<n>): …` and list them in the summary.

### Planned stops

When the tests of a part's criteria are green, commit and stop. The trigger is the
named tests passing, nothing else: not a feeling of a good place to pause, not an
amount of code. Where the plan names a check instead of a test, the trigger is the check
done, with its result shown. Say:

> **T3, stop 1 of 2: <part>.**
>
> | # | Criterion | Test | |
> |---|---|---|---|
> | 1 | <criterion> | <test> | ✓ |
> | 2 | <criterion> | <test> | ✓ |
>
> Read: `<hash>` <what is in the commit>, `<hash>` <what is in the commit>.
> <One or two phrases: what was decided in this part and what comes in the next one.>
>
> Continue?

Wait. On a correction, fix this part before starting the next: that is what the stop is
for, the next part is not written yet. There is no stop after the last part; it ends
in the closing summary. A unit with no planned stops runs straight to Step 4.

If the user says the plan was updated while you were working, merge the feature branch
into the task branch, reread `tasks/T<n>.md` and the unit's card, say what changed for
you, and continue from the part you were on.

## Step 4. Verify

Run the task's **Verification** commands and show the output. Every criterion must be
proven the way its row in the plan says. Where the row names a test, the test exists and
passes. Where it names a check (a run, a page to open, a query to read), do the check and
show what was seen. A criterion you could not prove that way is a stop, not a footnote;
putting a check in place of a named test is the user's call, not yours.

When `plan.md` names this unit in **Joined after**, the parts meet here for the first
time. Do what "To see it" says, show the result, and ask the user to look at it before
the merge.

## Step 5. Review, relayed

Ask for a fresh-context review of the branch diff: the bundled `/code-review` skill, or
a read-only subagent given the diff and the task's criteria table. Tell the reviewer
what to look for:

- what affects correctness or the stated criteria, and nothing beyond them;
- **whether each test really asserts its criterion**: the expected result from the
  plan, checked on the outcome, not a call to a double and not whatever the code
  happens to return;
- behaviour in the code that no criterion covers;
- code that reads as assembled in pieces: a function doing two jobs, a special case
  bolted onto a general rule.

A review by the same context that wrote the code is the last resort; label it
"self-check" so the user weighs it accordingly. Then **relay** the findings as
ordinary markdown:

> **Review of T3.** <n> findings.
>
> 1. **<the consequence in one phrase>** — [file:57](path/to/file:57)
>    Reviewer: <the point>. Me: <I agree and will fix it | I disagree, because … | this is
>    outside the task, I propose a note in feedback>.
> 2. …
>
> What do we fix?

Fix only what the user picks. A reviewer told to find gaps finds some in sound code;
chasing all of them is exactly how a clean unit becomes a pile of defensive code.
Minor style findings get one line each, five at most.

## Step 6. Close and merge on request

Write the result to `docs/stepwise/<slug>/tasks/T<n>.result.md`, set `status: review`,
commit both, and end with the same text in chat: a summary the user can read without
the diff. The file is what the master session has once this session is gone; `finish`
writes the PR description from it. It is yours alone: nobody else edits
it, and in the task file you still change nothing but the status.

> **T3 is ready.** Branch `stepwise/<slug>/T3`, <k> commits.
>
> **What was done.** <Three to five sentences: behaviour, not files.>
>
> | # | Criterion | Test | |
> |---|---|---|---|
> | 1 | <criterion> | <test> | ✓ |
>
> **Deviations from the plan:** <none | list>
> **Unplanned stops:** <none | where I stopped, which trigger, what we decided>
> **TODO(T3):** <none | list>
> **Notes in feedback/:** <none | file names>
>
> Read line by line: <what the tests do not prove: a query, the code that connects the
> parts> — [file](path/to/file).
> The tests are enough for: <what the criteria cover completely>.
>
> What do we do with the branch?
> 1. **Merge and clean up**: merge into `feature/<slug>`, delete the task branch and this worktree.
> 2. **Merge only**: the branch and the worktree stay.
> 3. **Do not merge**: status `review`, we merge later through `/stepwise:status`.

The result file holds the summary down to "The tests are enough for"; the question about
the branch is for the chat only. Below the summary the file has one part that the chat
does not get, **For the log** (common.md, "The log"): the friction with what worked
instead, the findings of the review with what the user chose to fix, and what the user
corrected on the way, in their words; or none.

Merging does not require switching branches. You are usually in a worktree while the
feature branch is checked out in the main checkout; git can run the merge there
directly. Find the main checkout with `git worktree list` (its first line) and check
two things: it is on `feature/<slug>` and its working tree is clean (`git -C <main>
status --porcelain` prints nothing). Then:

```bash
git -C <main> merge --no-ff stepwise/<slug>/T<n> -m "Merge T<n>: <name>"
```

Set `status: done` in the task file through the same `git -C <main>` (edit the file
under `<main>`, commit there), add the lines of your result to the log (common.md, "The
log"), and report the merge commit.

When the main checkout is on another branch and the feature branch is checked out
nowhere, check it out in this worktree, merge here, and switch back to the task branch
unless the user chose "clean up". When the main checkout is dirty, or the feature
branch is busy in a third worktree, do not merge: leave the task at `review`, say
exactly why, and point to `/stepwise:status <slug>`, which merges from the master
session.

On "clean up", after a successful merge. Two facts about git fix the order: it refuses
to delete a branch that is checked out in any worktree, and `branch -d` deletes only
what is merged into the branch it is run from. So the task branch is deleted from a
checkout that is on `feature/<slug>`, once no worktree holds it.

- **Merged through the main checkout** (the usual case): the worktree goes first and
  the branch second, both in **one** command, because once the worktree is removed
  this session's directory is gone and a second call has nowhere to run.

  ```bash
  git -C <main> worktree remove <this worktree path> && git -C <main> branch -d stepwise/<slug>/T<n>
  ```
- **Merged here, with `feature/<slug>` checked out in this session**: you did not
  switch back, so nothing holds the task branch. Delete it here with `git branch -d`.
  Then, when this is a worktree and not the main checkout itself, remove it as the
  very last command: `git -C <main> worktree remove <this worktree path>`.

Say before removing the worktree that the session's directory disappears with it and
the session can be closed. `worktree remove` refuses when the worktree holds modified
or untracked files: do not add `--force`; show what is there and let the user decide.
Delete no other branch; the `claude/*` ones the app made stay.

On "merge only", leave the branch and the worktree. On "do not merge", leave
everything at `review`.

## Stop-and-ask triggers

Stop implementing and ask when any of these holds. The question is cheap; the hack
you would otherwise write is not.

- The plan contradicts the code in a way that changes the approach or the criteria.
- A file outside **Boundaries** must change.
- A contract listed under **Produces** or in `plan.md` **Contracts** must change.
- A root decision in `plan.md` must change, or the unit needs one that nothing settles
  (common.md, "Root decisions").
- A criterion cannot be met as written, or cannot be proven the way its row says.
- **You are writing logic that no criterion covers.** The unit is growing past the
  behaviour that was agreed.
- **You want to change the expected result in a test of an approved criterion.** The
  code and the criterion disagree; which one is wrong is the user's call.
- **The unit needs code of another kind**: rules that want to read storage, code that
  talks to an outside system and wants to decide. Usually visible as a dependency that
  was not there.
- **A part turned up that the plan does not have.** The inside is built differently
  from what the planner thought.
- A second attempt at the same fix failed. The third attempt is the one that produces
  the hack.
- You are about to copy a block that exists elsewhere. Duplication is a seam the plan
  missed; it belongs in a note, not in the diff.

## Feedback notes

`docs/stepwise/<slug>/feedback/<YYYY-MM-DD>-T<n>-<short>.md`, short:

```markdown
---
task: T3
---

**What I found.** <fact, file:12>
**Why it concerns the whole plan.** <which units, contracts or criteria are affected>
**I propose.** <one or two options>
**What I am doing for now.** <stopped | continuing within the boundaries, working around this place>
```

Commit the note on the task branch and do not edit it afterwards. The master session
reads it from the branch in `replan` and closes it with a line in the journal. The one
note that does not go to the task branch is the one from the pre-flight check, when
the branch does not exist yet: see Step 2.
