---
name: skill-authoring
description: Create or improve personal Agent Skills with SKILL.md instructions, clear activation guidance, and supporting resources.
---

# Skill authoring

Use this skill when creating or updating a personal Agent Skill.

## Structure

Keep each skill in a directory named with a stable lowercase kebab-case identifier:

```text
.copilot/skills/<skill-name>/SKILL.md
.copilot/skills/<skill-name>/scripts/
.copilot/skills/<skill-name>/references/
.copilot/skills/<skill-name>/assets/
```

The `SKILL.md` frontmatter must include:

- `name`: a lowercase kebab-case identifier that normally matches the directory name
- `description`: a concise statement of what the skill does and when it should be used

Keep the instructions focused, actionable, and testable. Put reusable scripts or reference material in the skill directory instead of embedding large material in `SKILL.md`.
