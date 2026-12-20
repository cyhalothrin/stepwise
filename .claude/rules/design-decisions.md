---
paths:
  - "plugin/**"
---

# Design decisions of the plugin

These properties of the plugin are deliberate. Keep them when editing skills, and change one only when the user asks for exactly that.

- **No reviewer → coder loop.** Review findings go to the user, who picks what to fix. A reviewer told to find gaps finds some in sound code, and chasing them produces hacks.
- **No line counts** as a limit, target or estimate in any step. An early version had a cap, and it made the planner cut one algorithm into two tasks.
- **No automatic advance** to the next step. The user types every command, so a wrong direction costs one message.
- **Workers never edit `plan.md`.** Units run in parallel on separate branches, and a shared file would conflict at every merge.
- **Approved criteria change only through `replan`.** A worker who could adjust them would fit the expectations to the code.
