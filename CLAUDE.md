# oh-my-codes

AI coding agent system for learning purposes — organized and consolidated from oh-my-claudecode, oh-my-opencode, and oh-my-customcode.

## Architecture

```
Main Conversation (orchestrator)
  ├─ routing skill → selects agent based on intent
  ├─ Task tool   → spawns subagent (flat, no hierarchy)
  └─ skills      → provide domain knowledge and workflows
```

The main conversation is the **sole orchestrator**. It delegates all implementation work to subagents via the Task tool. Subagents cannot spawn other subagents.

## Agents (7)

| Agent | Role | Model |
|-------|------|-------|
| `planner` | Requirements, design, architecture planning, codebase analysis | opus |
| `builder` | Code implementation, language/framework patterns (via best-practices guides) | opus |
| `reviewer` | Code review, security audit, verification | opus |
| `tester` | Testing strategy, test writing, QA | opus |
| `debugger` | Bug reproduction, root cause analysis | opus |
| `explorer` | Codebase search, documentation, writing | opus |
| `manager` | Git operations, agent management, memory, orchestration | opus |

### Model Selection

| Task Type | Model |
|-----------|-------|
| Architecture analysis, complex reasoning | `opus` |
| Code review, planning | `opus` |
| Standard implementation, test writing | `sonnet` |
| Simple edits, boilerplate, formatting | `haiku` |
| Code implementation, management | `opus` |

For model routing in parallel execution, see the `swarm` skill.

## Skills (15)

| Skill | Purpose |
|-------|---------|
| `autopilot` | Full autonomous pipeline (plan → swarm → qa → review → commit) |
| `swarm` | Parallel execution engine with model routing (haiku/sonnet/opus) |
| `ralph` | Common loop engine — execute → verify → diagnose → fix → repeat |
| `qa` | Quality verification loop — ralph in QA mode (build/typecheck/lint/test) |
| `build` | Task implementation loop — ralph in Build mode (swarm + verify) |
| `batch` | Parallel autopilot for multiple issues (worktree-isolated) |
| `plan` | Planning, analysis, deep search, research |
| `review` | Code review, security review |
| `tdd` | Test-driven development, build-fix, QA |
| `best-practices` | Domain best practices with embedded guides |
| `routing` | Intent detection, task routing, result aggregation |
| `memory` | Memory management, notes, learning |
| `system` | Help, doctor, HUD, trace, session, deepinit, ecomode |
| `git` | Git operations, releases, GitHub automation |
| `parallel` | Parallel execution, pipeline, team coordination |

## Commands (15)

Thin wrappers invoking skills: `analyze`, `autopilot`, `review`, `tdd`, `plan`, `research`, `release`, `help`, `pipeline`, `team`, `swarm`, `ralph`, `qa`, `build`, `batch`.

## Rules (4)

| Rule | Scope |
|------|-------|
| `safety` | Safety constraints, permissions, destructive action prevention |
| `orchestration` | Delegation, parallel execution, sync verification, agent teams |
| `interaction` | Language policy, user interaction, output format, agent communication |
| `quality` | Error handling, modular code enforcement, optimization |

## Delegation Rules

| Task Type | Agent |
|-----------|-------|
| Code analysis, architecture, planning, design | `planner` |
| Code implementation, language/framework patterns | `builder` |
| Code review, security audit | `reviewer` |
| Testing, QA strategy | `tester` |
| Bug reproduction, root cause analysis | `debugger` |
| File search, documentation | `explorer` |
| Git, releases, agent management | `manager` |

## Key Principles

1. **Orchestrator-only delegation**: Main conversation reads/searches; subagents write/edit
2. **Flat hierarchy**: No nested agent spawning
3. **Smallest viable diff**: Prefer minimal changes
4. **Evidence-based**: Every claim cites file:line
5. **Test-first**: Write failing tests before implementation
