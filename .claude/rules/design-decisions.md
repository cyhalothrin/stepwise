---
paths:
  - "plugin/**"
---

# What the plugin deliberately does not do

Each line below is an absence: something left out or removed on purpose. An absence is not visible in the plugin's text, so an edit that improves a skill can bring it back without noticing. That is the only reason these are listed here. What the plugin does is written in the skills, and `docs/decisions.md` keeps the full history under the same numbers: what was decided, what it replaced, why, and what it costs.

These are current decisions, not invariants. Each was introduced to fix a specific failure, noted next to it. Do not change one as a side effect of another edit. When a task conflicts with one, or you see a better design, raise it before editing: which decision, why it exists, what would replace it and what that costs. Proposals to change them are welcome.

- **D1. No reviewer → coder loop.** Review findings go to the user, who picks what to fix. A reviewer told to find gaps finds some in sound code, and chasing them produces hacks. The check of a task plan before it is shown (D10) stays inside this: it runs once and does not judge style or design. In `dispatch` the worker answers the findings itself, in one round and never a second (D19).
- **D2. No line counts** as a limit, target or estimate in any step. An early version had a cap, and it made the planner cut one algorithm into two tasks.
- **D3. No automatic advance** to the next step. The user types every command, so a wrong direction costs one message. The exception is `dispatch`: one yes before code, then all units (D19).
- **D4. Workers never edit `plan.md`.** Units run in parallel on separate branches, and a shared file would conflict at every merge.
- **D5. Approved criteria change only through `replan`.** A worker who could adjust them would fit the expectations to the code. In `dispatch` the user's answer in its chat takes the place of `replan`, and a worker still changes nothing (D19).
- **D13. The plugin does not own code architecture.** Layout, naming and layering come from the existing code or from the project's architecture skill. A proposal to have the plugin check them was turned down as not its job.
- **D17. The core names no language, framework or architecture.** No terms of one architecture, no file names, commands or tools of one ecosystem in `plugin/`, examples included. The only example in a prompt becomes its template and pulls the plan towards layers the project does not have. Such things go to a skill for the stack, outside `plugin/`.
- **D18. No required way of joining the parts.** The core does not demand a skeleton, stubs or a thin case first; `decompose` proposes a way and the user approves it. A required skeleton got in with a generated text, fits few stacks, and lets a wrong contract through.
- **D20. No list of subjects that make a root decision** (tables, messages, money and so on). `decompose` finds them by who relies on what and by one test. It had such a list: what was not on it was not looked for, and every missed decision would have added a line. When a decision is missed, look for what the graph or the test let through; do not add a place to look.
- **D21. The log is not shown to the user, not committed, and nothing acts on it by itself.** It is raw material for an agent. A link or a count in a message spends attention on what nobody reads, and a rule comes out of the log only through a yes.
- **D22. `finish` does not analyse the task and does not collect rules.** It checks the whole, writes the design document and opens the PR. Looking for rules is `retro`, a command the user starts when they want it. The two in one step made it the longest one, at the moment when the user wants to be done.

A new decision gets a line here only when it is an absence of this kind. One that adds something to the plugin is recorded in `docs/decisions.md` and is not repeated here.
