# ketrampilan

Claude Code plugin marketplace.

## Install

Inside Claude Code:

```
/plugin marketplace add ericsonrumuy7/ketrampilan
/plugin install ketrampilan@ketrampilan
```

## Skills

| Skill | What it does |
| --- | --- |
| `/maksud` | Restates your goal and the problem you are solving, before any work starts. |
| `/tulis` | Writes or rewrites technical docs so they are clear on the first read. |

## Adding a skill

Create `plugins/ketrampilan/skills/<name>/SKILL.md` with `name` and `description` frontmatter, then bump `version` in `plugin.json`.
