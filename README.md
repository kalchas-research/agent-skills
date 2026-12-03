# kalchas-research/agent-skills

Agent skills maintained by Kalchas Research for use with the `skills` CLI.

## Install

```bash
# List available skills
skills add kalchas-research/agent-skills --list

# Install all skills globally
skills add kalchas-research/agent-skills -g

# Install a specific skill globally
skills add kalchas-research/agent-skills --skill lseg-data -g

# Update installed skills
skills update -g
```

## Available Skills

| Skill | Path | Description |
| --- | --- | --- |
| `ask-questions` | [`skills/ask-questions`](skills/ask-questions/SKILL.md) | Structured, decision-focused questioning phase before action to establish shared understanding, test load-bearing premises, and confirm execution plans. |
| `lseg-data` | [`skills/lseg-data`](skills/lseg-data/SKILL.md) | Guidance for the LSEG Data Library for Python (Access, Content, and Delivery layers, sessions, RICs, `TR.*` fields, streams, and Client File Store). |

## Repository Layout

Each skill lives in `skills/<skill-name>/` with a `SKILL.md` containing `name` and `description` YAML frontmatter, plus any optional supporting files (such as `reference/`).
