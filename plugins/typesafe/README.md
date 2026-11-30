# TypeSafe

Use the `typesafe-ai` skill to build, review, or debug integrations with the TypeSafe System One API.
It covers question design, request state, probability thresholds, and testing.

## Install in Codex

Add the [GitHub marketplace](https://github.com/kjanat/agent-plugins) and install the plugin.

```sh
codex plugin marketplace add kjanat/agent-plugins
codex plugin add typesafe@kjanat
```

If you already configured the GitHub marketplace, run `codex plugin marketplace upgrade kjanat`
before installing to pick up the latest catalog.

To test changes from a local checkout, add that checkout as the marketplace source.

```sh
codex plugin marketplace add ~/projects/agent-plugins
codex plugin add typesafe@kjanat
```

Start a new Codex session and ask it to use the TypeSafe skill for your integration.

## Install in Claude Code

Add the `kjanat` marketplace and install TypeSafe. Claude Code fetches the plugin directly from
the upstream repository at the commit pinned in the marketplace. Renovate can update that pin
on Mondays and automerges its update PRs.

```sh
claude plugin marketplace add kjanat/agent-plugins
claude plugin install typesafe@kjanat
```

If you already configured the marketplace, run `claude plugin marketplace update kjanat` to
refresh its catalog before installing.

## Upstream

The skill bundled for Codex and its MIT license come from [TypeSafe AI's upstream plugin at version 0.6.2](https://github.com/typesafe-ai/skills/tree/302eea662c54bca6730873fe245bec1d69ebc23d).
