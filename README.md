# stepwise

A Claude Code plugin for medium and large tasks: explicit steps, each one ending with your
"yes", or one approval and an autonomous build. What it does and how to use it: [plugin/README.md](plugin/README.md).

## Installation

```bash
claude plugin marketplace add cyhalothrin/stepwise
claude plugin install stepwise@stepwise
```

## Layout

```
.claude-plugin/marketplace.json   a marketplace of one plugin, source: ./plugin
plugin/                           the plugin itself; installing copies only this
```

Everything that is needed only for development (scenarios, tests, runs) lives outside
`plugin/`. Files of the plugin must not refer to anything outside `plugin/`: after
installation it is not there.
