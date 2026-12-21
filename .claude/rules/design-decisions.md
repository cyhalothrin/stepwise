---
paths:
  - "plugin/**"
---

# Current design decisions

These are the plugin's current design decisions, not invariants. Each was introduced to fix a specific failure, noted next to it. Do not change one as a side effect of another edit. When a task conflicts with one, or you see a better design, raise it before editing: which decision, why it exists, what would replace it and what that costs. Proposals to change them are welcome.

- **No reviewer → coder loop.** Review findings go to the user, who picks what to fix. A reviewer told to find gaps finds some in sound code, and chasing them produces hacks.
- **No line counts** as a limit, target or estimate in any step. An early version had a cap, and it made the planner cut one algorithm into two tasks.
- **No automatic advance** to the next step. The user types every command, so a wrong direction costs one message.
- **Workers never edit `plan.md`.** Units run in parallel on separate branches, and a shared file would conflict at every merge.
- **Approved criteria change only through `replan`.** A worker who could adjust them would fit the expectations to the code.
