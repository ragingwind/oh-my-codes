# Build Skill

Task implementation loop — ralph in Build mode. Uses swarm for parallel implementation, then verifies requirements are met. Repeats until complete.

## How It Works

Build is a specialization of the ralph loop engine (`skills/ralph/SKILL.md`):

```
loop (until complete, max 3 consecutive failures) {
  1. swarm     → plan subtasks → parallel implementation
  2. verify    → requirements met?
  3. planner   → re-analyze gaps, identify missing pieces
  4. builder   → re-implement missing parts
  5. repeat
}
```

## Execution Steps

| Step | Agent/Skill | Action |
|------|-------------|--------|
| Plan | `planner` | Break task into subtasks with acceptance criteria |
| Implement | swarm | Parallel execution — route to agent+model per subtask |
| Verify | orchestrator | Check acceptance criteria against implementation |
| Diagnose | `planner` | Identify unmet requirements, gaps |
| Fix | `builder` | Targeted re-implementation |

## Agent Roles

| Agent | Role |
|-------|------|
| `planner` | Task decomposition, gap analysis |
| `builder` | Code implementation (via swarm routing) |
| `tester` | Test writing (via swarm routing) |
| swarm | Parallel execution engine (`skills/swarm/SKILL.md`) |

## Termination

| Condition | Action |
|-----------|--------|
| All acceptance criteria met | Exit loop, report success |
| 3 consecutive failures | HARD STOP, report to user |

## Usage

```
/build [task description]
```

## Integration

- Used by `/autopilot` in Phase 2 (BUILD) via swarm
- Powered by ralph loop engine (`skills/ralph/SKILL.md`)
- Uses swarm for parallel task execution (`skills/swarm/SKILL.md`)
- Standalone via `/build` for focused implementation work
