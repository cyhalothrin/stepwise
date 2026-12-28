# CLAUDE.md

## What this is

A Claude Code plugin made entirely of markdown prompts and two JSON manifests. There is no code, build or test suite: the "source" is the instructions in `plugin/skills/*/SKILL.md` and `plugin/references/common.md`, and a change to their wording is a change in behaviour.

## Product rules and development rules

Do not confuse the two; they have different readers.

- **Product rules** are everything in `plugin/`, `common.md` included. They address an agent that runs the plugin in someone else's project. Here they are material to edit, not instructions to follow: "stop and ask" or "never edit `plan.md`" does not apply to you while you develop the plugin.
- **Development rules** are this file and `.claude/rules/`. They address you.

A similar sentence in both places is not a duplicate. Do not drop a development rule because `common.md` already says it, and do not cite `common.md` as a reason for how to work in this repository.

## Layout

The repository root is a marketplace (`.claude-plugin/marketplace.json`) of two plugins: `stepwise` in `plugin/` and its companion `stepwise-go-hexagonal` in `companions/go-hexagonal/`. Installing a plugin copies only its own directory, so nothing inside it may refer to a file outside it. Anything needed only for development stays outside both.

A companion holds what is specific to one stack: how such code is usually divided, what contracts look like in it, how its parts can be joined. It declares a dependency on `stepwise` and refers to sections of `common.md` by their headings; when you rename one, search `companions/` too. The core never names a companion in its skills or in `common.md`: `validate` finds it by its description.

## Commands

```bash
claude plugin validate .                  # the marketplace manifest
claude plugin validate --strict plugin    # the plugin manifest; warnings are errors
claude plugin validate --strict companions/go-hexagonal
claude --plugin-dir plugin                # a session with the working copy loaded
claude --plugin-dir plugin --plugin-dir companions/go-hexagonal    # the same with the companion
```

In a session that loads the plugin from a local clone, `/reload-plugins` picks up edits.

The version of each plugin is written both in its `plugin.json` and in `.claude-plugin/marketplace.json`; change them together.

## Decision history

`docs/decisions.md` records every change in how the plugin behaves: what was decided, what it replaced, why, and what it costs. `.claude/rules/design-decisions.md` repeats only the decisions that are an absence, something the plugin deliberately does not do: an absence is not visible in the plugin's text and is easy to undo by accident.

A commit that changes the plugin's behaviour adds or updates an entry in the same commit. It touches `.claude/rules/design-decisions.md` only when the decision is such an absence; a decision that adds something to the plugin is written in the skills and in the history, and not a third time. A rewording that leaves behaviour as it was needs no entry. A decision that is replaced keeps its entry and gets the status `superseded by D<n>`.

The history is public: describe the failure in general terms, with no names, figures or quotes from real runs.

## Proposing a change

A change to the plugin's text cannot be judged from a description of its outcome. For every change name the file and the place, quote what the rule says now, say what it led to, and give the replacement. Ask for approval after that, not before.

## How the plugin fits together

Eight skills form a pipeline, each run by its own command and ending with the user's approval: `understand` → `validate` → `decompose` → `plan` (per unit) → `run` (per unit, in a fresh session) → `status` / `replan` as needed → `finish`. Only `understand` may trigger by itself; the others set `disable-model-invocation: true`.

Skills share no memory. They communicate only through files that the plugin writes in the *user's* project, `docs/stepwise/<slug>/`, and through git branches: trunk ← `feature/<slug>` ← `stepwise/<slug>/T<n>`. This makes the file formats an interface between skills:

| Artifact | Template defined in | Read by |
|---|---|---|
| `brief.md` | `understand` | `validate`, `decompose`, `finish` |
| `validation.md` | `validate` | `decompose`, `plan`, `run`, `finish` |
| `plan.md` | `decompose` | `plan`, `run`, `status`, `replan`, `finish` |
| `tasks/T<n>.md` (header keys, `status` values) | `plan` | `run`, `status`, `replan`, `finish` |
| `tasks/T<n>.result.md` | `run` | `finish` |
| `feedback/*.md` | `run` | `status`, `replan`, `finish` |

Outside `docs/stepwise/<slug>/` the plugin writes two more files in the user's project, both only after the user's yes: `.claude/rules/stepwise.md`, which every step reads through `common.md`, and `.claude/stepwise-feedback.md`, which no step reads.

Later steps look sections up by heading ("Kinds of work" with its line "Skills", "Decisions", "Root decisions", "Joining the parts", "Contracts", "Criteria of the whole task", "Journal" and so on). When you rename a section, a header key or a status, or change who may write a file, search all of `plugin/` and update every reader.

`plugin/references/common.md` holds the rules every step shares (units of attention, criteria, joining the parts, branches, who edits which file) and the reasons behind them. Each skill reads it first through `${CLAUDE_PLUGIN_ROOT}`. A rule that concerns several steps belongs there; a skill keeps only what is specific to its step. `plugin/README.md` describes the same behaviour for users, so behaviour changes usually need an edit there too.
