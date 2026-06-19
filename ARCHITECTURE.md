# Architecture: Hermes Superpowers Workflow

## Overview

Superpowers Workflow implements a 3-phase methodology for feature development in Hermes Agent. Each phase has clear inputs, gates, and outputs, forming a pipeline that transforms a raw idea into a reviewed implementation.

```
Raw Idea
    │
    ▼
┌─────────────────────────────────────────────────────┐
│ Phase 1: BRAINSTORMING                              │
│   1.1 Explore project context                       │
│   1.2 Ask clarifying questions                      │
│   1.3 Propose 2-3 approaches                        │
│   1.4 Present design in sections                    │
│   1.5 Write design doc                              │
│   1.6 Spec self-review                              │
│   1.7 User reviews spec                             │
│   1.8 Create implementation plan                    │
│                                                     │
│   HARD GATE: User approves spec                     │
└────────────────────────┬────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│ Phase 2: WORKTREE ISOLATION                         │
│   2.0 Detect existing isolation                     │
│   2.1 Ask user about worktree                       │
│   2.2 Create worktree (or skip)                     │
│   2.3 Report worktree status                        │
│   2.4 Auto-setup project                            │
│   2.5 Verify clean baseline (tests)                 │
│                                                     │
│   HARD GATE: Clean baseline confirmed               │
└────────────────────────┬────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│ Phase 3: SUBAGENT-DRIVEN DEVELOPMENT                │
│   3.1 Read plan, create todo                        │
│   3.2 Per-task loop: dispatch → spec review → qa    │
│   3.3 Final integration review                      │
│   3.4 Finish: cleanup worktree, offer merge/PR      │
└─────────────────────────────────────────────────────┘
                         │
                         ▼
                  Reviewed Implementation
```

## Design Principles

### 1. Gates Before Action

Every phase has a hard gate that must be passed before the next phase starts:
- **Phase 1 → 2:** User-approved spec
- **Phase 2 → 3:** Clean git baseline with passing tests

### 2. Read-Only Design Phase

Phase 1 never mutates project code. The only files created are:
- `docs/superpowers/specs/<date>-<topic>-design.md` — design document
- `.hermes/plans/<date>-<topic>-plan.md` — implementation plan

### 3. Isolation via Git Worktree

Phase 2 isolates all implementation changes in a git worktree. The main working tree is never modified during development. This enables:
- Clean diff review before merge
- Parallel feature development
- Risk-free experimentation

### 4. Fresh Subagent Per Task

Each task in Phase 3 runs in a fresh `delegate_task` with its own context. No task inherits state from previous tasks. This prevents context leakage and ensures each task is independently verifiable.

### 5. Two-Stage Review

Every task passes two independent reviews:
1. **Spec Compliance** — does the implementation match the spec?
2. **Code Quality** — is the code clean, tested, maintainable?

Order matters: spec compliance always runs first.

## Component Interactions

```
┌─────────────┐    delegates to     ┌──────────────────┐
│ Hermes      │ ──────────────────→ │ delegate_task     │
│ Agent       │                     │ (subagent per     │
│ (This skill)│                     │  task)            │
│             │ ←────────────────── │                  │
└─────────────┘    returns result   └──────────────────┘
       │                                      │
       │ uses                                 │ uses
       ▼                                      ▼
┌─────────────┐                     ┌──────────────────┐
│ Git         │                     │ Hermes Tools      │
│ (worktree,  │                     │ (terminal, file,  │
│  commit)    │                     │  read, search)    │
└─────────────┘                     └──────────────────┘
```

## Related Skills Integration

| Skill | Role |
|-------|------|
| `plan` | Writes implementation plans (Phase 1.8) |
| `subagent-driven-development` | Executes plans per-task (Phase 3) |
| `test-driven-development` | TDD cycle within each task |
| `systematic-debugging` | Root cause investigation for blockers |
| `requesting-code-review` | Pre-commit verification pipeline |

## File Structure

```
docs/superpowers/specs/          ← Design documents (Phase 1)
  YYYY-MM-DD-<topic>-design.md

.hermes/plans/                   ← Implementation plans (Phase 1.8)
  YYYY-MM-DD-<topic>-plan.md

.worktrees/                      ← Git worktrees (Phase 2)
  feat/<branch-name>/

scripts/                         ← (optional) Helper scripts
```

## Constraints

- **max_concurrent_children: 3** — Hermes allows max 3 parallel subagents. Tasks in Phase 3 are sequential, not parallel.
- **Windows git-bash** — Some `git worktree remove` operations need `-f` flag on Windows. Skill includes fallback with `rm -rf`.
- **CPU-only laptop** — Local model inference is slow. The skill is designed for cloud API models.
