# stepwise

A Claude Code plugin for medium and large tasks: eight explicit steps, each one ending
with your "yes". What it does and how to use it: [plugin/README.md](plugin/README.md).

## Installation

```bash
claude plugin marketplace add cyhalothrin/stepwise
claude plugin install stepwise@stepwise
```

For Go services built as ports and adapters there is a companion. It brings stepwise with
it: [companions/go-hexagonal/README.md](companions/go-hexagonal/README.md).

```bash
claude plugin install stepwise-go-hexagonal@stepwise
```

## Layout

```
.claude-plugin/marketplace.json   the marketplace: stepwise and its companions
plugin/                           stepwise itself; installing copies only this
companions/go-hexagonal/          stepwise-go-hexagonal, a plugin of its own
```

Everything that is needed only for development (scenarios, tests, runs) lives outside
these two directories. Files of a plugin must not refer to anything outside its own
directory: after installation it is not there.
