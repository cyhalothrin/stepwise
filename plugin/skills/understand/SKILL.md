---
name: understand
description: "First step of the stepwise workflow for medium and large coding tasks: understand the task through a short question map BEFORE reading any code, challenge the user's solution, and write a short brief with the criteria of the whole task as examples. Use it when the user starts a feature, refactor, migration or integration that will touch several packages or layers, says 'let's plan this', 'let's figure it out first', 'this is a big task' or the same in any other language, or types '/stepwise:understand'. Not for one-file fixes, which plain plan mode handles."
argument-hint: "<task description>"
---

# stepwise: understand

Read `${CLAUDE_PLUGIN_ROOT}/references/common.md` first.

Goal: know what the user wants and why, and surface the simpler version if there is
one, **without reading the code**. Not CLAUDE.md, not the file tree, not git log. Code
knowledge makes you pattern-match the request onto existing structures and stop asking
real questions. Facts about the code are written down as questions for `validate`, not
answered now. If `docs/glossary.md` exists, read it so you use the project's words;
that is vocabulary, not architecture.

The task is `$ARGUMENTS`. If it is empty, ask for a description in one line and stop.

## Why a map and not an interview

One question per message gets deep answers but takes thirty turns. A map lets the user
answer the questions that matter to them in one go, skip the ones that do not, and
see the whole territory, which is often enough for them to notice what they forgot.
Follow-ups then go only where the answers were thin. Three to five user turns in total.

## Step 1. The map

One message. Group questions by dimension, at most 12 in total. Prefer questions whose
answer changes the plan. When the request already answers a dimension, do not re-ask
it: keep at most one question there that sharpens what was said (a number behind
"slow", a priority between two stated goals) or drop the block. The template is a
menu, not a form.

```markdown
Before I look at the code I want to understand the task. Answer what you think matters,
skip the rest or say "your call".

**Why**
1. What breaks or is missing today, and who feels it?
2. How will we know it is done? Give two or three examples: in this situation this
   should happen, and in that one it should not.

**Scope**
3. What is definitely in? What is definitely out, although it could be in?
4. What is the smallest version that is already useful?

**Constraints**
5. What must not change: contracts, schemas, compatibility, deadlines?
6. Which decisions are already made and not up for discussion?

**Risks**
7. What is the worst thing that can go wrong?
8. Which of your assumptions may turn out to be wrong?

**Questions for the code** (no need to answer, I will check them myself in validate)
- …
```

The last block matters. Every question about how the code behaves goes there rather
than to the user. Asking the user "does the repository already have a retry helper"
spends their patience on something you can read in two minutes later.

## Step 2. Follow-ups

At most two rounds. Only where an answer is too vague to act on: "faster" without a
number, "like now" without saying what "now" is, a scope that contradicts a
constraint. When the user says "your call", record it as a decision left to
`validate` and move on.

## Step 3. What worries me

Up to three points, only if you have them, either as their own message or at the end
of the last follow-up round when the answers already make them clear. This is the
stress test the user values: the moment where the task gets simpler or gets dropped.
Challenge the user's solution, not their goal.

- Is there a smaller version that reaches the same goal? Name it concretely.
- Does a constraint contradict a goal? Say which and ask which wins.
- Is the motivation validated or assumed? If assumed, what would check it cheaply?

Do not offer your own design here. You have not seen the code; a design now would be
guesswork dressed as advice.

## Step 4. The brief

Propose the slug and show the brief in the message, about 40 lines. Write it to
`docs/stepwise/<slug>/brief.md` only after the user's yes; until then the user corrects
text in chat, not a file.

```markdown
# <Task name>

**Motivation.** <One paragraph: what hurts, for whom, why now.>

**Goal.** <One or two sentences: what will be true when the task is done.>

**Criteria of the whole task.**
1. <example: in this situation this happens>
2. <example: in this situation it does not happen, and why>

**Non-goals.**
- <what could be in but is not, and why>

**Constraints.**
- <what must not change>

**Decisions made by the user.**
- <decision> — <why>

**Risks.**
- <risk> — <how we check it>

**Questions for the code.**
- <a fact to establish in validate>

**Not settled yet.**
- <within the task, but still too vague to ask precisely>
```

**Criteria of the whole task** are the user's own examples of done, three to seven, in the
form "in this situation this happens". They are what `decompose` later hands out
to units and what `finish` checks, so a rule stated in the conversation that is not in
this list will be nobody's. When the user gave rules instead of examples (thresholds,
conditions, exceptions), write each rule as an example and read the list back: rules
that affect each other show up here, long before anyone cuts the work.

Gate: "Is the brief right? If so, I will write it to `docs/stepwise/<slug>/brief.md`; next is
`/stepwise:validate <slug>`." On the yes, create the directory, write the file, and
stop. Do not commit it: `decompose` creates the feature branch and commits the whole
`docs/stepwise/<slug>/` there, so nothing from this workflow lands on the trunk.
