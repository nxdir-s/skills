# Skills

My personal collection of [Claude Code](https://claude.com/claude-code) skills — and, soon, agents — packaged as the `nxdir-skills` plugin so you can install everything with two commands.

## Installation

From any Claude Code session:

```
/plugin marketplace add nxdir-s/skills
/plugin install nxdir-skills@nxdir
```

Skills are namespaced under the plugin, e.g. `/nxdir-skills:changelog`. To pull the latest changes later, run `/plugin marketplace update nxdir` — every push to `main` is a new version.

## What's inside

```
.claude-plugin/   plugin and marketplace manifests
skills/           one directory per skill, each with a SKILL.md
agents/           (planned) one markdown file per agent
```

## Skills

| Skill | Invocation | What it does | Usage notes |
|---|---|---|---|
| changelog | `/nxdir-skills:changelog` | Writes a markdown changelog entry for the current coding session, capturing what changed and the reasoning behind it | Writes into **your** project at `docs/changelogs/YYYY-MM-DD-<slug>.md` and maintains an index at `docs/changelogs/README.md` (created if missing). Skip it if your project keeps docs elsewhere. |

## Agents (planned)

No agents yet. When added, each will live at `agents/<name>.md` and load automatically with the plugin as `nxdir-skills:<name>` — just run `/plugin marketplace update nxdir`, no reinstall needed.

## License

MIT — see [LICENSE](LICENSE).
