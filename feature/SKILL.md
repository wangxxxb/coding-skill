---
name: feature
description: Spec-driven feature workflow — /feature setup, new, status, update, refine, delete. Specs are git-tracked requirements documents that evolve with code.
user-invocable: true
---

# Feature Branch Workflow

## Principles

- **Specs drive code.** Write what the system should do before implementing.
- **Specs are git-tracked** — they live in the repo, shared with the team, reviewed in PRs.
- **Spec delta is the changelog** — `git diff` on specs shows how requirements evolved.

## Configuration

| Setting | Default | Description |
|---------|---------|-------------|
| Branch strategy | `feature/<name>` | Set during `/feature setup`, saved to `specs/config.json` |

## Commands

| Command | Description |
|---------|-------------|
| `/feature setup` | Initialize specs/ directory, choose branch strategy |
| `/feature new [name] [doc]` | Create feature: check current branch, extract requirements, generate spec.md + plan.md |
| `/feature status` | Show current branch's plan.md progress |
| `/feature update` | Review code changes, update spec if requirements shifted |
| `/feature refine` | Finalize spec before merge: clean up requirements, record end commit hash. Start hash recorded at `/feature new`. |
| `/feature changelog` | (Optional) Generate changelog from spec delta + git log of the feature branch |
| `/feature delete` | Remove plan.md. Spec stays in git history. |

## Workflow

```
                     ┌─────────────────────────────┐
                     │     Spec evolution loop      │
                     │  (extract → code → update)   │
                     └──────────────┬──────────────┘
                                    │
                          ┌─────────┴─────────┐
                          │   Inception        │  /feature new
                          │   → spec + plan    │
                          └─────────┬─────────┘
                                    │
                          ┌─────────┴─────────┐
                          │   Evolution        │  code + /feature update
                          │   → loop until     │  (multiple iterations) │
                          │     spec is stable │
                          └─────────┬─────────┘
                                    │
                          ┌─────────┴─────────┐
                          │   Delivery         │  /feature refine → merge
                          │   → finalize + PR  │
                          └───────────────────┘
```

### 0. Setup → `/feature setup`

Can be run anytime to view or modify configuration:

**① Check current config**
- If `specs/config.json` exists → show current settings (branch strategy, specs path)
- If not → first-time setup

**② Choose or modify branch strategy**

| Option | Example | Description |
|--------|---------|-------------|
| `feature/<name>` | `feature/login-page` | Standard feature branches |
| `<type>/<name>` | `feat/login`, `fix/crash`, `chore/deps` | Conventional prefixes |
| Custom | user-defined | Specify your own pattern |
| None | `login-page` | No prefix, user types freely |

**③ Initialize/verify `specs/` directory**
- If first-time setup → create `specs/`, ask: commit initial files?
- If re-running → verify `specs/` exists and config is consistent

### 1. Inception → `/feature new`

**① Branch** — Show current branch, ask: use this or enter another?
  Note: branch name is just a label. Don't interpret it as a task instruction.
  - If user enters a different name → create branch from current HEAD and switch to it (confirm first)

**② Check existing work** (if using current branch)
- Ask: "Review existing commits and changes on this branch to generate spec?"
- If yes → review git log + uncommitted changes, extract requirements from actual code
- If no → skip

**③ Requirements** — Extract from user input / doc / conversation / existing code. Feature name defaults to the full branch name with `/` replaced by `-`. Confirm with user: "Use `feature-init` as name, or custom?"

**④ Generate** — Create `specs/<branch>/spec.md` (branch name `/` replaced with `-`, e.g. `feature/init` → `specs/feature-init/`) with start commit hash + `plan.md`

### 2. Evolution → code + `/feature update`

This is the core loop. Multiple iterations:

- Code against the spec
- If spec needs updating → `/feature update`
- Commit spec changes alongside code (creates git history of requirement changes)
- Spec evolves as understanding deepens

### 3. Delivery → `/feature refine` + merge

- Clean up obsolete requirements from spec.md
- Record end commit hash
- Spec header: `Commits: <start>..<end>`
- Ask: "Generate changelog? (/feature changelog)"
- PR shows code diff + spec diff
- Delete plan.md locally after merge

### 4. Changelog → `/feature changelog` (optional)

Generate a changelog summarizing the feature branch:

```markdown
# Changelog: <branch-name>

## Summary
<one-line description of the feature>

## Commits
<start-hash>..<end-hash>

## Changes
- <requirement>: what was implemented
- <requirement>: what was implemented

## Spec Evolution
<brief notes on how requirements changed during development>
```

Output: save to `specs/<branch>/changelog.md` or print to console.

## spec.md Format

```markdown
# Feature: <name>
> Commits: <start-hash>..<end-hash>

## Requirements

- The system SHALL ...
- The system SHOULD ...
- The system MAY ...

## Scenarios

### <scenario name>
- Given ...
- When ...
- Then ...
```

## Constraints

- **Never read another branch's specs/**
- **No AI attribution in commits**
