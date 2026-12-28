# stepwise-go-hexagonal

A companion of [stepwise](https://github.com/cyhalothrin/stepwise) for Go services built
as ports and adapters. stepwise itself knows no language and no architecture; this plugin
tells it how such a service is usually divided and proven.

It holds one skill and no commands. You keep using the commands of stepwise.

- **Kinds of work**: pure core, repository, client or publisher, orchestration, shell, and
  what proves the result of each.
- **Contracts**: ports, dto, interfaces on the consumer's side.
- **Joining the parts**: when a skeleton on stubs is worth its price and how it is built,
  and when one thin real case is the better first unit.

Package layout and naming are not here. They come from your code or from your own
architecture skill.

## Installation

```bash
claude plugin marketplace add cyhalothrin/stepwise
claude plugin install stepwise-go-hexagonal@stepwise
```

stepwise is installed with it.

## How it is used

`/stepwise:validate` looks through the available skills, loads this one when the code of
the task is such a service, and names it in `validation.md` in the line "Skills". The later
steps load it from there. To keep it out of a task, say so in `validate`.
