# webskills

Agent skills for web work. Small, editable, composable — install via the terminal, then invoke from your coding agent.

## Install

```bash
npx skills add levasi/webskills
```

Target a specific agent:

```bash
npx skills add levasi/webskills -a cursor
```

Install specific skills only:

```bash
npx skills add levasi/webskills --skill <skill-name>
```

Update later with:

```bash
npx skills update
```

## Skills

| Skill | Invoke | Purpose |
|-------|--------|---------|
| [`cleanup-code-audit`](./skills/cleanup-code-audit/SKILL.md) | `/cleanup-code-audit` | Dead code, unused exports, duplication, and high-value refactors — report-only by default |
| [`commit-batch-feature`](./skills/commit-batch-feature/SKILL.md) | `/commit-batch-feature` | Split uncommitted work into atomic [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) batches, preview, then commit/push safely |
| [`design-ux-audit`](./skills/design-ux-audit/SKILL.md) | `/design-ux-audit` | Design Standards & UX Auditor — WCAG, HIG/Material, Nielsen, Gestalt, ISO 9241 |

## Layout

```
skills/
  <skill-name>/
    SKILL.md
```

Each skill is a directory with a `SKILL.md` (YAML frontmatter + instructions). Compatible with [skills.sh](https://skills.sh) / `npx skills`. While developing this repo, the same skill also lives under `.cursor/skills/` so Cursor can load it locally.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` (and mirror under `.cursor/skills/<skill-name>/` if you want it active in this repo)
2. Set frontmatter `name` (must match the directory) and `description`
3. Write the agent instructions in the body
4. Push — consumers pick it up with `npx skills add` / `update`
