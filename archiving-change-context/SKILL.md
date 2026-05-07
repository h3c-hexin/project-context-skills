---
name: archiving-change-context
description: Use when significant implementation work is complete and future agents need a lightweight factual record of what changed, why, behavior before and after, decisions, verification, and follow-ups without adopting OpenSpec.
---

# Archiving Change Context

## Overview

Create a small, factual change archive after meaningful work completes. Preserve why the change matters without editing the current project map unless explicitly asked.

**Core principle:** `changes/` stores history. Project context docs store the current map. Do not mix them by default.

## When to Use

Use after:

- A Superpowers plan or similar implementation effort is complete
- A major feature, behavior change, architecture change, migration, or subsystem shift lands
- The change includes decisions, trade-offs, verification results, or follow-ups future agents should know
- The user asks to archive change context, write a lightweight change record, or preserve why something changed

Do not use for:

- Typo fixes, style-only edits, lint-only changes, or small internal refactors
- Work still in progress
- Full requirements/spec governance; use a spec system for that
- Commit history replacement; git remains the source for exact code diffs

## Output Location

Default structure:

```text
docs/project-context/
├── project-overview.md
├── architecture.md
├── features.md
├── progress.md
└── changes/
    ├── README.md
    └── YYYY-MM-DD-change-slug.md
```

If the project already has a change archive convention, follow it. Otherwise use `docs/project-context/changes/`.

## Strict Boundary

By default, this skill may create or update only:

```text
docs/project-context/changes/YYYY-MM-DD-change-slug.md
docs/project-context/changes/README.md
```

It must not modify these files unless the user explicitly asks to update project context too:

```text
docs/project-context/project-overview.md
docs/project-context/architecture.md
docs/project-context/features.md
docs/project-context/progress.md
docs/project-context/subsystems/*.md
```

If those current-map documents appear stale, report refresh suggestions and recommend `refreshing-project-context`. Do not silently update them.

## Workflow

1. Identify evidence: completed plan, git diff/log, tests run, files changed, existing project-context docs.
2. Decide if archive is warranted. If not significant, say no archive needed.
3. Create one change record under `docs/project-context/changes/`.
4. Identify whether current project-context docs may be stale.
5. Add a `Suggested Project Context Refresh` section to the response, not to the archive file, listing which docs likely need `refreshing-project-context` and why.
6. Only update current project-context docs if the user explicitly requested that combined action.

## Change Record Template

```markdown
# YYYY-MM-DD: <Change Title>

## Summary
- Fact: <one or two sentences describing the completed change>

## Why
- Fact: <verified reason from user request, plan, issue, bug, or code evidence>
- Assumption: <only if useful and clearly marked>

## Behavior Before
- Fact: <observable previous behavior or limitation>

## Behavior After
- Fact: <observable new behavior>

## Key Decisions
- Fact: <decision and verified rationale>
- Unknown: <decision rationale not recoverable, if relevant>

## Implementation Notes
- Fact: <important modules/files touched and why they matter>
- Fact: <data flow, API, config, migration, or compatibility notes if any>

## Verification
- Fact: `<command>` passed/failed/not run, with result
- Fact: <tests added or updated>
- Unknown: <coverage gap if not verified>

## Follow-Ups
- <actionable known follow-up, or "None known">

## References
- Plan: <path if available>
- Commits/PR/Issue: <links or hashes if available>
```

Keep each section short. Prefer bullets over prose. Omit sections that truly do not apply, except `Summary`, `Behavior After`, and `Verification`.

## Fact Discipline

Every substantive claim must be labeled:

```text
Fact:        backed by code, tests, plan, git history, issue, PR, or user statement
Assumption:  inferred but not verified
Unknown:     cannot determine from available evidence
```

Never promote an assumption to fact. If the reason for a decision is not recoverable, write `Unknown` rather than inventing rationale.

## Project Context Update Rules

| Change effect | Default action |
|---|---|
| Feature moved status | Suggest `refreshing-project-context` for `features.md` |
| Module boundary/data flow changed | Suggest `refreshing-project-context` for `architecture.md` or subsystem doc |
| Current work/next priority/blocker changed | Suggest `refreshing-project-context` for `progress.md` |
| Only historical details matter | Write change record only |
| No durable context changed | No project-context refresh suggestion |

If the user explicitly asks to also update project context, preserve `refreshing-project-context` rules: `progress.md` contains current state, not a log, and recently completed stays at 3-5 meaningful items.

## Response Refresh Suggestions

After archiving, include this only when relevant:

```markdown
## Suggested Project Context Refresh
- `features.md`: <why it may be stale>
- `progress.md`: <why it may be stale>
- `architecture.md`: <why it may be stale>

Recommended next step: run `refreshing-project-context` if you want the current project map updated.
```

## README Index

Create or update `docs/project-context/changes/README.md` with a compact index:

```markdown
# Change Context Archive

Lightweight factual records for significant completed changes. Git remains the source for exact diffs.

## Entries
- [YYYY-MM-DD: Change title](./YYYY-MM-DD-change-slug.md) - one-line outcome
```

## Quick Reference

| Situation | Action |
|---|---|
| Significant feature completed | Create change record; suggest `features.md`/`progress.md` refresh if needed |
| Architecture changed | Create change record; suggest architecture refresh |
| TDD/test work only | Archive only if behavior or verification strategy changed |
| Small bugfix | Usually no archive; suggest refresh only if future agents would be misled |
| Missing evidence | Mark `Unknown` or ask one focused question |

## Common Mistakes

| Mistake | Fix |
|---|---|
| Turning `progress.md` into a changelog | Put history in `changes/`; keep progress current |
| Updating current project docs by default | Write refresh suggestions instead |
| Writing OpenSpec-style full specs | Record lightweight context only |
| Guessing why decisions were made | Use `Unknown` or cite evidence |
| Recording every commit | Archive only meaningful completed changes |
| Updating all docs | Touch only `changes/` unless explicitly asked |
| Omitting verification | Record commands, results, and gaps |

## Red Flags

Stop and correct course if you think:

- "More detail is safer"
- "This reason is obvious from the code"
- "Progress can hold the history"
- "No need to check existing docs"
- "The user mentioned stale docs, so I can update them"
- "Tests probably passed"

These usually produce stale or misleading project context.
