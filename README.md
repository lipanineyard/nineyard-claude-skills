# NineYard Claude skills

Shared Claude Code skills for the NineYard team. Only the maintainer pushes here; everyone else has read access.

## Install (once)

```
/plugin marketplace add lipanineyard/nineyard-claude-skills
/plugin install nineyard@nineyard-skills
```

(In the Claude Code CLI you can use `/plugin marketplace add …` / `/plugin install …` instead.)

**Updates are automatic:** the plugin checks GitHub in the background on every session start; a new version is used from the next start. Manual update: `claude plugin marketplace update nineyard-skills && claude plugin update nineyard@nineyard-skills`.

## Skills

| Skill | Run | What it does |
|---|---|---|
| `pr-review` | `/nineyard:pr-review <PR# or URL>` or "review PR 123" | Read-only review: Goal / Makes sense / Ready to merge / Data / Other components / Fits the app / verified Bugs / AI comments |

## Suggesting a change

Open an issue or send the maintainer the change. When a review prints a **Suggested lesson** line, send it to the maintainer to add to `macroscope-lessons.md`.

## Maintainer

Edit in this clone → commit → push → `/plugin marketplace update nineyard-skills`.
To let your own reviews append lessons straight into this clone, set in `~/.claude/settings.json`:

```json
{ "env": { "NINEYARD_SKILLS_REPO": "C:/Users/<you>/source/repos/nineyard-claude-skills" } }
```
