# webskills

Agent skills for web work. Small, editable, composable — install via the terminal, then invoke from your coding agent.

## Install

```bash
npx skills add levasi/webskills
```

Target a specific agent:

```bash
npx skills add levasi/webskills -a cursor
npx skills add levasi/webskills -a claude-code
npx skills add levasi/webskills -a codex
```

Install specific skills only:

```bash
npx skills add levasi/webskills --skill <skill-name>
```

Install every skill in this repo:

```bash
npx skills add levasi/webskills --all
```

### Update vs new skills

`npx skills update` only **refreshes skills already in your lock file**. It does **not** discover skills added to this repo after your original install ([skills#591](https://github.com/vercel-labs/skills/issues/591)).

| Goal | Command |
|------|---------|
| Refresh skills you already installed | `npx skills update` |
| Add a skill that is new in this repo | `npx skills add levasi/webskills --skill <skill-name>` |
| Install / re-sync all skills from this repo | `npx skills add levasi/webskills --all` |
| Let your agent do both (after installing `webskills-update`) | `/webskills-update` |

Example — after `design-ux-audit` was published, existing consumers still need:

```bash
npx skills add levasi/webskills --skill design-ux-audit
```

## Skills

| Skill | Invoke | Purpose |
|-------|--------|---------|
| [`agency-run`](./skills/agency-run/SKILL.md) | `/agency-run` | Agency lead — intake brief, staff the lane, emit the first handoff |
| [`agency-creative-director`](./skills/agency-creative-director/SKILL.md) | `/agency-creative-director` | Creative direction, big idea, tone — market cues inform judgment; hands off to PM |
| [`agency-pm`](./skills/agency-pm/SKILL.md) | `/agency-pm` | Product brief, scope cuts, priorities, acceptance criteria |
| [`agency-designer`](./skills/agency-designer/SKILL.md) | `/agency-designer` | Flows, UX/UI direction, implementation-ready design notes |
| [`agency-engineer`](./skills/agency-engineer/SKILL.md) | `/agency-engineer` | Build against the handoff using repo patterns |
| [`agency-qa`](./skills/agency-qa/SKILL.md) | `/agency-qa` | Verify acceptance criteria; bugs with repro; sign-off |
| [`cleanup-code-audit`](./skills/cleanup-code-audit/SKILL.md) | `/cleanup-code-audit` | Dead code, unused exports, duplication, and high-value refactors — report-only by default |
| [`commit-batch-feature`](./skills/commit-batch-feature/SKILL.md) | `/commit-batch-feature` | Split uncommitted work into atomic [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) batches, preview, then commit/push safely |
| [`design-ux-audit`](./skills/design-ux-audit/SKILL.md) | `/design-ux-audit` | Design Standards & UX Auditor — WCAG, HIG/Material, Nielsen, Gestalt, ISO 9241 |
| [`styling-rules`](./skills/styling-rules/SKILL.md) | auto | Class naming and styling rules — no BEM, no inline Tailwind utility classes, full class names in CSS/SCSS, zero-runtime CSS Modules setup for Next.js |
| [`nextjs-standards`](./skills/nextjs-standards/SKILL.md) | auto | Next.js App Router standards — structure, Server vs Client Components, test placement (Vitest + RTL + Playwright); used by the agency engineer, architect and QA; complements Vercel's `nextjs` skill for API depth |
| [`webskills-update`](./skills/webskills-update/SKILL.md) | `/webskills-update` | Refresh installed webskills and offer skills added to the repo since your install |

### Agency roles

Digital product agency lane. Roles hand off with a shared **Agency handoff** block (goal, constraints, decisions, open questions, artifacts, acceptance criteria, next skill). Full template: [`skills/agency-run/handoff.md`](./skills/agency-run/handoff.md).

```text
/agency-run → /agency-creative-director → /agency-pm → /agency-designer → /agency-engineer → /agency-qa
```

1. Start with `/agency-run` (or jump straight to a role if you already have a brief).
2. Each role ends by naming the next invoke — run that skill in a follow-up turn.
3. Skip a role only when its outputs already exist (orchestrator and PM will say so).
4. Specialists stay available: `/design-ux-audit`, `/cleanup-code-audit`, `/commit-batch-feature`.
5. In Next.js repos, engineer, architect and QA apply `nextjs-standards` (install it alongside the agency skills).

Consumers who installed this repo earlier need to **add** the new skills (update alone will not discover them):

```bash
npx skills add levasi/webskills --skill agency-run --skill agency-creative-director --skill agency-pm --skill agency-designer --skill agency-engineer --skill agency-qa --skill nextjs-standards --skill styling-rules
```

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
4. Push — consumers must **add** the new skill (`npx skills add levasi/webskills --skill <skill-name>` or `--all`). `npx skills update` alone will not install it
