---
name: status
description: "Bookkeeping step of the stepwise workflow, in the master session: one table of all units (status, branch, merged or not, open notes), then merge the task branches that are waiting at review into the feature branch on the user's word. No plan changes; those are /stepwise:replan."
argument-hint: "<slug>"
disable-model-invocation: true
---

# stepwise: status

Read `${CLAUDE_PLUGIN_ROOT}/references/common.md` first. Run on the feature branch in
the main checkout. Two jobs: the picture, and the merges a worker could not do.

## Part 1. The table

List the task branches with `git branch --list 'stepwise/<slug>/*'` and which of them
are merged (`git branch --merged feature/<slug>`). For every task:

- **No branch, or the branch is merged**: the header in the checkout is current.
- **A branch that is not merged**: the worker changes the status there, so read the
  header from the branch tip, `git show stepwise/<slug>/T<n>:docs/stepwise/<slug>/tasks/T<n>.md`.
  The copy in the checkout still says `planned` and is stale.

Notes are found the same way: `feedback/` in the checkout plus
`git ls-tree --name-only stepwise/<slug>/T<n> docs/stepwise/<slug>/feedback/` on every
unmerged branch. A note is open until the journal in `plan.md` names it.

Print one table as ordinary markdown and nothing else around it:

| Task | Unit | Status | Branch | Merged | Notes |
|---|---|---|---|---|---|
| T1 | One discount, end to end | done | stepwise/<slug>/T1 | yes | — |
| T2 | Matching rules | review | stepwise/<slug>/T2 | no | 2026-10-05-T2-config-dup (open) |
| T3 | Loading orders | planned | — | — | — |

Under the table, one line each for anything that needs attention: a task at `draft`
(its plan was written and never approved: point to `/stepwise:plan`), a task at `review`
not merged, an open note (point to `/stepwise:replan`), a task already at `review` or
`done` while a task it depends on ("Depends on" in `plan.md`) is not merged yet,
temporary code that is still in the tree although the task that removes it ("Joining the
parts" in `plan.md`) is `done`, every task `done` (point to `/stepwise:finish`).

If nothing is waiting at `review`, stop here.

## Part 2. Merges

For every task at `review`, in dependency order (a task goes after the tasks it
depends on in `plan.md`), ask: "Merge T2 into `feature/<slug>`?" On the yes:

```bash
git merge --no-ff stepwise/<slug>/T2 -m "Merge T2: <name>"
```

The merge brings the worker's copy of the task file, with `status: review`. Set `status:
done` in `tasks/T2.md`, commit, add the lines of its result to the log (common.md, "The
log"), and report the merge commit. Offer to delete the merged task branch (`git branch
-d`) only when no worktree has it checked out (`git worktree list`): while one does, git
refuses, and that worktree is the user's to remove first.

A merge conflict is not yours to resolve silently. Show the conflicting files, say
which tasks touched them, and ask whether to resolve here or send the task back
through `/stepwise:replan`.
