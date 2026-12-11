---
name: webskills-update
description: >-
  Update installed skills from levasi/webskills and install skills that were
  added to the repo since the last install. Use when the user invokes
  /webskills-update or asks to update, refresh or sync webskills.
disable-model-invocation: true
---

# Update webskills

`npx skills update` only refreshes skills already installed; it does not find skills added to the repo later. This skill does both.

Source: `levasi/webskills` (https://github.com/levasi/webskills).

## Workflow

```
Update progress:
- [ ] List installed skills and their scope
- [ ] List skills available in the repo
- [ ] Refresh installed skills
- [ ] Offer new skills; install the ones the user picks
- [ ] Report what changed
```

### 1. See what is installed

```bash
npx skills ls
```

Note which webskills are installed, whether they are project-level or global (`-g`), and which agents they target (Cursor, Claude Code, Codex, …).

### 2. See what the repo offers

```bash
npx skills add levasi/webskills --list
```

Compare with step 1. **New** = in the repo but not installed.

### 3. Refresh installed skills

```bash
npx skills update -y
```

Add `-g` for global installs or `-p` for project installs, to match step 1. If the user named specific skills, pass them: `npx skills update <skill> [...]`.

### 4. Install new skills (ask first)

List the new skills with their one-line purpose and ask which to install. Do not install without the user's pick. Then, matching the scope and agents from step 1:

```bash
npx skills add levasi/webskills --skill <name> [--skill <name>] -a <agent> [-g] -y
```

If the user wants everything: `npx skills add levasi/webskills --all`.

### 5. Report

- Skills refreshed
- Skills newly installed
- Skills skipped (offered, not chosen)
- Any errors, with the command output

Tell the user to start a new agent session so updated skills are loaded.

## Rules

1. Never remove skills unless the user asks (`npx skills remove <name>`).
2. Keep the existing scope (project vs global) and agents; do not widen them silently.
3. If `npx` or network access fails, stop and show the error; do not edit skill files by hand.
