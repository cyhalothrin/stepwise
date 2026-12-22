---
paths:
  - "plugin/**"
---

# Current design decisions

These are the plugin's current design decisions, not invariants. Each was introduced to fix a specific failure, noted next to it. The number is its entry in `docs/decisions.md`, which keeps the full history: what was decided, what it replaced, why, and what it costs. Do not change one as a side effect of another edit. When a task conflicts with one, or you see a better design, raise it before editing: which decision, why it exists, what would replace it and what that costs. Proposals to change them are welcome.

- **D1. No reviewer → coder loop.** Review findings go to the user, who picks what to fix. A reviewer told to find gaps finds some in sound code, and chasing them produces hacks.
- **D2. No line counts** as a limit, target or estimate in any step. An early version had a cap, and it made the planner cut one algorithm into two tasks.
- **D3. No automatic advance** to the next step. The user types every command, so a wrong direction costs one message.
- **D4. Workers never edit `plan.md`.** Units run in parallel on separate branches, and a shared file would conflict at every merge.
- **D5. Approved criteria change only through `replan`.** A worker who could adjust them would fit the expectations to the code.
- **D6. Root decisions are shown before the cut.** `decompose` first shows what is stored, what crosses the service boundary, money rules, algorithms on growing data and irreversible steps, each as the thing itself, with a gate of its own. A data model once surfaced in the plan of a late unit, after the earlier units were planned around another assumption.
- **D7. Essence criteria are the user's, edge cases are the planner's.** The worker changes neither. An edge case whose outcome the essence criterion leaves open is shown to the user as the planner's choice. Most rows of a criteria table were the planner's, and the user approved them in bulk without seeing which carried a choice.
- **D8. A task plan has two parts, and the user approves the first.** "For approval" (decisions, data, load, departures from the card, questions) is shown in chat; "For the worker" stays in the file behind a link. One text for both readers grew to the size the worker needs, and the user's choices drowned in it.
- **D9. Four questions separate a decision from an implementation note.** Would changing the choice change the result seen from outside, what is stored or sent, a contract or the card, or the load in production? One yes: the user sees it. Unsure: the user sees it. Decisions lists mixed the few items to weigh with local choices and restated upstream decisions.
- **D10. A fresh-context check before the plan is shown.** One pass, five checks, evidence for every finding, no opinion on style or design. The planner corrects what has one right answer; choices go to the user, which keeps it inside D1. Plans stated untrue facts about the code and mismatched contract fields, and the user was the only check.
- **D11. A plan draft is on disk before the approval and committed after it.** The status `draft` marks it; `run` does not start from one. A plan that lived only in chat could not be opened or linked, and a long session could lose it.
- **D12. Remarks are stored in the repository, through a gate.** `finish` and `replan` offer what holds beyond the task as rules under `.claude/rules/` of the user's project; each is shown with text, file and scope and written only after its own yes; the scope is narrow by default. A run left nothing behind, and the same remark was made again in the next task.
- **D13. The plugin does not own code architecture.** Layout, naming and layering come from the existing code or from the project's architecture skill. A proposal to have the plugin check them was turned down as not its job.
