---
name: initializing-project-context
description: Use when an existing repository lacks durable project overview, architecture, feature, or progress documents that future agents need to orient themselves correctly
---

# Initializing Project Context

## Overview

Create the smallest sufficient set of agent-first project context documents. Code facts only — never fabricate architecture or write feature specs.

**Core principle:** Minimum documents for the project's actual complexity. Don't create files the project doesn't need.

## When to Use

- Starting sustained work in a repo with no `AGENTS.md` / `CLAUDE.md` or `docs/project-context/`
- Project has grown and existing agent context docs no longer help agents orient
- Handing project to a new agentic worker and need reliable context
- After significant restructuring that invalidates prior docs

**Do NOT use when:**
- Project already has up-to-date `AGENTS.md` / `CLAUDE.md` + `docs/project-context/` — use `refreshing-project-context` instead
- Task is a one-off script or throwaway prototype
- The goal is to design a new feature — use `brainstorming` instead
- The goal is to write an implementation plan — use `writing-plans` instead

## Project Sizing

```dot
digraph sizing {
    "Single package, few dirs?" [shape=diamond];
    "Monorepo / multi-service?" [shape=diamond];
    "Small docs" [shape=box];
    "Standard docs" [shape=box];
    "Composite docs" [shape=box];

    "Single package, few dirs?" -> "Small docs" [label="yes"];
    "Single package, few dirs?" -> "Monorepo / multi-service?" [label="no"];
    "Monorepo / multi-service?" -> "Composite docs" [label="yes"];
    "Monorepo / multi-service?" -> "Standard docs" [label="no"];
}
```

| Size | Signals | Create |
|------|---------|--------|
| Small | Single package, few dirs, no apps/packages/services | `AGENTS.md`, `docs/project-context/project-overview.md`, `docs/project-context/progress.md` |
| Standard | Multiple modules but not monorepo | Small + `docs/project-context/architecture.md`, `docs/project-context/features.md` |
| Composite | `apps/`, `packages/`, `services/`, multi-runtime | Standard + `docs/project-context/subsystems/<name>.md` for each subsystem |

## Language

Match the language of existing project docs (`README.md`, `CLAUDE.md`, `docs/project-context/`). If no existing docs, match the user's current conversation language.

**Never mix languages within a single document.**

## Document Rules

**AGENTS.md** (use `CLAUDE.md` in Claude Code projects — it auto-injects, `AGENTS.md` does not)
- An on-demand INDEX, not a mandatory reading list — agent picks docs based on task, not reads all
- For each document, give a one-line trigger condition that tells the agent WHEN to read it
- Format example:
  ```markdown
  ## Project Docs
  - project overview → docs/project-context/project-overview.md
  - module boundaries → docs/project-context/architecture.md
  - backend work → docs/project-context/subsystems/backend.md
  - frontend work → docs/project-context/subsystems/frontend.md
  ```
- Also: default language, test/build commands, forbidden actions, conflict handling rules
- Keep under 40 lines

**project-overview.md**
- Project purpose, users, current phase, tech stack
- Explicit non-goals
- Mark unknowns as `Unknown`, not guesses

**architecture.md**
- Module boundaries and data flow only
- Cross-subsystem relationships for composite projects
- Key constraints agents must not violate
- Do NOT describe every file

**features.md**
- Feature states: Completed / In progress / Planned / Out of scope
- One-line boundaries, not specs
- Out of scope: only 3–5 items most likely to be mistaken as required

**progress.md**
- Current milestone (one sentence), current focus, next up, blockers
- Recently completed: last 3–5 meaningful items
- No historical log

**subsystems/<name>.md**
- Purpose, location, internal structure, run/test commands
- Dependencies and data flow
- Agent notes: what to read first, common pitfalls
- Never repeat root docs

## Fact Discipline

For every claim, choose one:

```text
Fact:       supported by code evidence
Assumption: inferred but not verified
Unknown:    cannot determine from codebase
```

Do not present Assumptions or Unknowns as Facts.

## Quick Reference

| Situation | Action |
|-----------|--------|
| Project has no docs | Create minimal set per sizing table |
| Already has agent docs | Use refreshing-project-context |
| Unsure fact | Mark as Unknown, don't guess |
| Subproject needs docs | Use `docs/project-context/subsystems/<name>.md` |
| No existing project docs | Follow current conversation language |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Creating every possible file | Use sizing table |
| Writing README-style marketing copy | Write agent navigation facts |
| Describing every directory in architecture.md | Module boundaries only |
| Guessing business logic from filenames | Mark as Unknown |
| Creating docs inside each subproject | Use `docs/project-context/subsystems/<name>.md` |
| Writing feature specs in features.md | Status + one-line boundary only |
| Forgetting Out of scope | Add only when it prevents agent overreach |
