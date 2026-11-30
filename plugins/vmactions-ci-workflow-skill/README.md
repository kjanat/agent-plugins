# vmactions-ci-workflow-skill

The `vmactions-ci` skill writes GitHub Actions CI with the [vmactions](https://vmactions.org)
`*-vm` actions. It covers FreeBSD, OpenBSD, NetBSD, DragonFlyBSD, GhostBSD, MidnightBSD, Solaris,
OmniOS, OpenIndiana, Tribblix, Haiku, GNU Hurd, openEuler, BlissOS, and non-x86_64 guests.

## Install in Claude Code

Claude Code fetches the skill directly from the upstream repository at the commit pinned in the
`kjanat` marketplace. Renovate can update that pin on Mondays and automerges its update PRs.

```sh
claude plugin marketplace add kjanat/agent-plugins
claude plugin install vmactions-ci-workflow-skill@kjanat
```

If you already configured the marketplace, run `claude plugin marketplace update kjanat` to
refresh its catalog before installing.

## Install in Codex

```sh
codex plugin marketplace add kjanat/agent-plugins
codex plugin add vmactions-ci-workflow-skill@kjanat
```

If you already configured the marketplace, run `codex plugin marketplace upgrade kjanat` before
installing.

## Upstream

The skill and its MIT license come from
[vmactions/vmactions-skill](https://github.com/vmactions/vmactions-skill). Codex reads skills only
from `<skills>/<name>/SKILL.md`. Upstream keeps `SKILL.md` at its root. This directory carries a
copy for Codex at the commit pinned in `.claude-plugin/marketplace.json`. After the pin moves,
refresh the copy and commit it:

```sh
mise run bootstrap.vmactions-skill
```
