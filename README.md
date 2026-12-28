# ketrampilan

Claude Code plugin marketplace.

## Install

From a local clone, inside Claude Code:

```
/plugin marketplace add /path/to/ketrampilan
/plugin install ketrampilan@ketrampilan
```

## Skills

| Skill | What it does |
| --- | --- |
| `/maksud` | Restates your goal and the problem you are solving, before any work starts. |

## Adding a skill

Create `plugins/ketrampilan/skills/<name>/SKILL.md` with `name` and `description` frontmatter, then bump `version` in `plugin.json`.
