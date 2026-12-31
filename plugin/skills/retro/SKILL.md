---
name: retro
description: "Outside the pipeline of the stepwise workflow, run whenever the user wants: go through the logs that the tasks of this project have left (docs/stepwise/*.journal.jsonl), find what keeps costing work or questions, and offer at most five rules for the project, each written only after its own yes. Changes no code and no plan."
argument-hint: "[slug] [remark]"
disable-model-invocation: true
---

# stepwise: retro

Read `${CLAUDE_PLUGIN_ROOT}/references/common.md` first, "The log" and "Standing
remarks" above all. Run in the main checkout: the logs are there. A slug in `$ARGUMENTS`
narrows the work to the log of that task; without one take them all. Any other text in
it is a remark of the user, and it is a candidate like the others. The answers to
earlier rules, in `docs/stepwise/retro.journal.jsonl`, are read in every case. With no
log and no remark, say so and stop.

This step does not tell how the tasks went. It looks for what to change so that the next
one costs less, and everything it changes is a rule in this project.

## Step 1. Read the logs

Give a read-only subagent the logs, the rules the project already has (`CLAUDE.md`,
`.claude/rules/`), the two sections of `common.md` and this step. It returns candidates,
each with the lines it rests on, first those whose like was seen in several tasks or
units. What to look for:

- **Friction**: the way around it is a rule already after one task. What should be
  repaired in the repository itself is named as work for a separate task.
- **Decisions the user corrected** (`of`): look at `basis` and `why_not_asked`. What was
  taken as settling the choice did not settle it, so the rule says what to ask about.
- **Other corrections, and answers that changed something**: the rule is what the user
  said, when it holds beyond the case.
- **Questions** that end `as_advised` or `left_to_agent` in task after task: the rule
  says what to decide without asking. One task proves nothing here.
- **Deviations, stops, notes and review findings** of the same sort in several units: the
  rule is what the planner or the worker did not know, or, when they are left as they are
  every time, that this is not a deviation or a finding here.

A rule the user has refused is not offered again unless something new speaks for it.

## Step 2. Offer the rules

At most five, those that would have saved the most work or questions; the others stay in
the logs, and the next `retro` weighs them again. Check each against the lines it rests
on first.

> 1. **<the rule in one or two sentences>**
>    File: `.claude/rules/<file>.md` · scope: `services/orders/**` · from: <what happened, in which tasks>
> 2. …
>
> **To repair in the repository:** <what no rule should have to get round | none>
>
> Which of these do I write down? Tell me too where a scope should be wider.

## Step 3. Write them

Write only the ones that got a yes and leave the files uncommitted: say which they are,
and commit when the user asks. Every answer, a no included, is a `rule` line in
`docs/stepwise/retro.journal.jsonl`. Finding nothing is a normal outcome; say so and
stop.
