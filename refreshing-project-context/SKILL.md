---
name: refreshing-project-context
description: Use after completing significant implementation, architecture changes, or milestone shifts, when project context documents may mislead future agents
---

# Refreshing Project Context

## Overview

Incrementally update project context so it remains accurate. Only touch documents the change actually affects. Delete stale history, don't append endlessly.

**Core principle:** Update the minimum. If the change doesn't affect how a future agent understands the project, update nothing.

## When to Use

- After completing a major feature or subsystem
- After architecture boundary changes
- After adding or removing a subsystem
- Before handing work to a new agentic worker
- When you notice docs contradict code during your own work

**Do NOT use when:**
- Change is a bugfix, style tweak, test addition, or internal refactor with no external behavior change
- Change is within a single file and doesn't affect module boundaries
- Only progress state changed and you're about to continue in the same session
- Project has no existing context docs — use `initializing-project-context` first

## Language Consistency

When updating existing documents, preserve their current language. Do not switch a Chinese document to English or vice versa. If creating a new document, follow the language of existing project context docs.

## Update Scope Check

```dot
digraph scope {
    "Affects architecture?" [shape=diamond];
    "Affects feature status?" [shape=diamond];
    "Affects subsystem internals?" [shape=diamond];
    "Affects progress/blockers?" [shape=diamond];
    "Update root docs" [shape=box];
    "Update subsystem doc" [shape=box];
    "Update progress" [shape=box];
    "No update" [shape=box];

    "Affects architecture?" -> "Update root docs" [label="yes"];
    "Affects architecture?" -> "Affects feature status?" [label="no"];
    "Affects feature status?" -> "Update root docs" [label="yes"];
    "Affects feature status?" -> "Affects subsystem internals?" [label="no"];
    "Affects subsystem internals?" -> "Update subsystem doc" [label="yes"];
    "Affects subsystem internals?" -> "Affects progress/blockers?" [label="no"];
    "Affects progress/blockers?" -> "Update progress" [label="yes"];
    "Affects progress/blockers?" -> "No update" [label="no"];
}
```

## Progress.md Maintenance

**Current Milestone**
- Keep one-sentence phase descriptor current

**Recently Completed**
- Keep 3–5 most recent meaningful items
- Remove items older than current milestone
- Move completed feature status to `features.md`

**Next Up**
- Replace finished items with actual next priorities
- Remove items that are no longer relevant

**Current Focus**
- Reflect what the project is actually doing now

**Blockers**
- Remove resolved blockers
- Add new ones that affect future work

## Conflict Handling

When code contradicts docs:

1. Report the conflict explicitly
2. State the code evidence
3. Propose the correction
4. If uncertain, add to `Open Questions` instead of overwriting

## Fact Discipline

Same as initializing: every claim must be `Fact`, `Assumption`, or `Unknown`. Do not "fix" docs by replacing one guess with another.

## Quick Reference

| Change Type | Action |
|-------------|--------|
| Feature completed | Update features.md + progress.md |
| Architecture changed | Update architecture.md + relevant subsystem docs |
| Bugfix / style tweak | No update needed |
| Progress.md is a long log | Clean to 3-5 recent items |
| Docs contradict code | Report conflict, propose fix, don't silently overwrite |
| Nothing affected | Say "No update needed" |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Updating docs after every commit | Use scope check |
| Appending to progress without deleting old items | Keep 3–5 recent, delete rest |
| Copying commit history into progress | Write current state, not log |
| Overwriting docs without reporting conflicts | Report first, then propose fix |
| Repeating root facts in subsystem docs | Update one place, reference the other |
| Updating features.md for UI-only changes | Only status changes matter |
| Claiming "updated" when nothing changed | Say "No update needed" instead |
