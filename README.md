# Project Context Skills Bundle

Give AI coding agents persistent, accurate project context across sessions and tools.

This is a skills-only bundle: no CLI, no state machine, no required workflow engine.

## Problem

AI agents start every new session with **zero project knowledge** — module boundaries, feature status, current progress are lost. The result:
- Repeating architecture explanations every session
- Agents fabricate architecture from filenames
- Zero context shared across tools (Claude Code, Codex, Copilot)

## Solution

A **structured documentation convention** + focused skills bundle. Agents self-orient by reading project docs on entry.

Bundle metadata lives in [`manifest.json`](manifest.json).

### The convention

```
project-root/
├── AGENTS.md                          # Entry index — tells agents which docs exist and when to read them
└── docs/project-context/
    ├── project-overview.md            # What the project is, explicit non-goals
    ├── architecture.md                # Module boundaries and data flow
    ├── features.md                    # Feature status
    ├── progress.md                    # Current state and next up
    ├── changes/                       # Lightweight archive for significant completed changes
    └── subsystems/                    # Composite projects only
        ├── backend.md
        └── frontend.md
```

`AGENTS.md` is an **on-demand index** — agents pick documents based on their task, not a mandatory reading list.
In Claude Code projects, this entry file is named `CLAUDE.md` instead (it auto-injects).

### Fact discipline

Every claim is classified:

```
Fact:        backed by code evidence
Assumption:  inferred but unverified
Unknown:     cannot determine from codebase
```

No guessing. No evidence? Write Unknown.

## Skills

### initializing-project-context

**When:** First sustained work in a repo with no structured agent docs.

**What:** Creates the smallest sufficient document set by project size:
- **Small** (single package, few dirs) → `AGENTS.md` + `project-overview.md` + `progress.md`
- **Standard** (multiple modules, not monorepo) → above + `architecture.md` + `features.md`
- **Composite** (`apps/`/`packages`/`services`/multi-runtime) → above + `subsystems/<name>.md` per subsystem

### refreshing-project-context

**When:** After completing major features, architecture changes, or milestone shifts.

**What:** Incrementally updates only the documents actually affected. Bug fixes, style tweaks, and internal refactors need no update.

### archiving-change-context

**When:** After significant implementation work completes and future agents need to know what changed, why, behavior before/after, decisions, verification, and follow-ups.

**What:** Creates a lightweight factual archive under `docs/project-context/changes/`. It does not update current project context docs by default; it reports refresh suggestions and recommends `refreshing-project-context` when the current map may be stale.

## Installation

### Claude Code

```bash
cp -r initializing-project-context ~/.claude/skills/
cp -r refreshing-project-context ~/.claude/skills/
cp -r archiving-change-context ~/.claude/skills/
```

### Codex CLI

```bash
cp -r initializing-project-context ~/.codex/skills/
cp -r refreshing-project-context ~/.codex/skills/
cp -r archiving-change-context ~/.codex/skills/
```

### OpenCode

```bash
cp -r initializing-project-context ~/.config/opencode/skills/
cp -r refreshing-project-context ~/.config/opencode/skills/
cp -r archiving-change-context ~/.config/opencode/skills/
```

### Other SKILL.md-compatible tools

Drop the directories into the tool's skills path.

## Usage

```
# New project, no docs
> initialize project context

# Major feature completed
> refresh project context

# Significant completed change needs historical context
> archive change context

# Docs contradict code
> refresh project context
```

## Design principles

- **Minimum documents.** Don't create files the project doesn't need.
- **Facts, not guesses.** Fact/Assumption/Unknown discipline on every claim.
- **Incremental updates.** Update docs when code meaningfully changes, not after every commit.
- **Tool-agnostic.** Plain Markdown. Any AI tool can read it.
- **Human-readable too.** No agent-only formats.

## License

MIT
