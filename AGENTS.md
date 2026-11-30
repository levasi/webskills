# Authoring skills in this repo

## Conventions

- Put skills under `skills/<skill-name>/SKILL.md` (optional category folders are fine)
- Mirror under `.cursor/skills/<skill-name>/` when you want the skill active while working in this repo
- `name` in frontmatter must match the directory name (lowercase, hyphens)
- `description` must say what the skill does and when to use it
- Prefer short `SKILL.md` bodies; put deep detail in sibling reference files
- User-invoked only: set `disable-model-invocation: true`
- Model-invoked (auto when relevant): omit that field

## Minimal SKILL.md

```markdown
---
name: example-skill
description: What it does. Use when <trigger scenarios>.
disable-model-invocation: true
---

# Example skill

## Instructions

1. ...
```

## Do not

- Copy skills from other public skill repos into this one
- Ship skills that assume a specific product unless named for it
