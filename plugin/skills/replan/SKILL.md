---
name: replan
description: "Master-session step of the stepwise workflow: work through workers' feedback notes and the user's own remarks, and change plan.md or task plans only with the user's permission, logging every change. Shows the task table for context; merging and status bookkeeping live in /stepwise:status."
argument-hint: "<slug>"
disable-model-invocation: true
---

# stepwise: replan

Read `${CLAUDE_PLUGIN_ROOT}/references/common.md` first. This is where `plan.md` and
approved task plans change after approval (rule 5 there names who else may touch
`plan.md` and for what). It does not merge branches and does not change task
statuses except to `needs_replan`; that bookkeeping is `/stepwise:status`.

## Part 1. The picture

Print the same table `status` prints (task, unit, status, branch, merged, notes),
built the same way: for a task with an unmerged branch the status and the notes are
read from the tip of that branch, not from the checkout (see "Where the current copy
is" in common.md). The table is context for the notes, nothing
more. If there are no open notes and the user brought no remark, say so, point to
`/stepwise:status` for merges or to `/stepwise:finish` when everything is done, and
stop.

## Part 2. Notes

**A remark from the user is a note too.** The user may bring one in the message: what
they saw reading merged units, a discrepancy a worker printed in chat because it could
not commit it, a doubt about the cut. Write it down before anything else, as a note in
`feedback/` in the format `run` uses, with `task:` naming the unit or units it is
about and a first line "Recorded in the master session from the user's words". Commit it on
the feature branch. From there it is handled like every other note, journal line
included: a plan changed straight from chat keeps no record of why it moved.

1. Read every open note (one the journal does not name yet), from the checkout or
   with `git show <branch>:<path>`, and the task files and `plan.md` sections it
   names.
2. For each note, state in the message: what the worker found, what it means for the
   plan, and the change you propose. Changes are concrete: which root decision, which
   unit's card, which contract line, which criterion, which new unit.
3. Ask, per note. Two notes may need different answers. Nothing is edited before the
   yes.
4. After the yes, edit `plan.md` (root decisions and their diagram, cards, contracts,
   criteria, table, order of planning, "Joining the parts") and then the task plans it
   affects, by how far the change goes:
   - **A correction** (a criterion reworded, a contract field added, a boundary
     moved): edit `tasks/T<n>.md` here, content only.
   - **A different design** (parts change, criteria regroup, the unit is cut
     differently): do not patch it. For a task that has no branch yet, set
     `status: needs_replan` and tell the user to run `/stepwise:plan <slug> T<n>`,
     which rewrites the file, or `/stepwise:dispatch <slug>`, which rewrites and builds
     it. For a task whose worker is already running, say so and let the user choose: stop that session and replan, or finish it as planned and
     put the change into a new unit.
   - **Never touch the `status` line of a task that has a branch.** The worker owns it
     there, and a second edit on the feature branch conflicts at the merge.
5. Close the note in the journal, not in the note file: append to **Journal** in
   `plan.md` the date, the note's file name and the decision. That line is what makes
   the note resolved. Commit on the feature branch, and add the `note` line to the log
   (common.md, "The log"); a subagent of `dispatch` leaves that to the session that
   started it.
6. If a worker is waiting, tell the user what to say to that session: "the plan is updated:
   merge `feature/<slug>` into the task branch, reread tasks/T<n>.md and continue". The
   worker merges the feature branch into its task branch to receive the change.

**A new unit goes through the same checks as in `decompose`**, with one difference.
Load the skills named in `validation.md` (common.md, "Skills for the stack"). Give the
unit a card: kind of work, way of verification, essence criteria, and how it relates to
the code that already exists, in the words `decompose` uses ("beside", "calls" and the
rest). In `decompose` nothing is built yet, so "rewrites" means the cut is wrong. Here
the code exists, and new behaviour sometimes does not fit the structure it has. Then the
new unit rewrites it openly: say so in the card, make the restructuring part of the
unit, and keep the criteria of the finished unit green. What is not allowed is the
quiet version, new behaviour bolted on beside a structure that no longer fits; that is
how a unit ends up reading like two.

**A changed root decision** changes every unit named under it. Show the decision in
its new concrete form, the way `decompose` shows one, and list the units that own it
or rely on it with what the change means for each: nothing, a correction, a different
design, or merged code that a new unit has to rewrite. Ask once the whole list is in
front of the user, not unit by unit.

**A changed criterion** is changed in both places, the unit's card in `plan.md` and the
task plan. Step 4 decides the rest: a rewording is a correction made here and the
status stays as it is; only a change that regroups the parts sends the task back to
`plan`.

**A remark that holds beyond this task.** A note, most often one recorded from the
user's words, may say something that would be true of the next task as well. After the
note is settled, offer it as a standing remark (common.md, "Standing remarks"): the
rule, the file, the scope, and a yes for each. Commit what was approved on the feature
branch, and add each answer to the log as a `rule` line. The change of the plan and the
rule are two questions; do not fold them into one yes.

A note that proposes new scope is a `brief.md` question, not a plan edit. Say so and
offer `/stepwise:understand` for that piece under a separate slug.
