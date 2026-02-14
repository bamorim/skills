# Skills

A collection of Claude Code skills for various workflows.

## Installation

```bash
npx skills ~/github.com/bamorim/skills
```

Or install from GitHub (once published):

```bash
npx skills bamorim/skills
```

## Available Skills

| Skill | Description |
|-------|-------------|
| [borumi-project](./borumi-project/) | Edit Borumi video project files (.bmprojbundle) using sqlite3 |

## Adding New Skills

1. Create a new directory for your skill
2. Add a `SKILL.md` file with YAML frontmatter:

```yaml
---
name: skill-name
description: Brief description of what the skill does
---

# Skill content here...
```

3. Commit and push
