# Ralph Skill

Common loop engine — executes a task repeatedly until the goal is met or a hard stop is reached. QA and Build modes are specializations of this pattern.

## Loop Pattern

```
loop {
  1. EXECUTE   → Run the mode-specific agent(s)
  2. VERIFY    → Check if goal is met
  3. DIAGNOSE  → On failure: planner analyzes root cause
  4. FIX       → builder applies the fix
  5. REPEAT    → Back to step 1
}
```

The **orchestrator** (main conversation) manages the loop. Agents are called via the Task tool at each step — flat hierarchy is maintained.

## Modes

### QA Mode (`/qa`)
Quality verification loop — ensures build, typecheck, lint, and tests all pass.

| Step | Agent | Action |
|------|-------|--------|
| Execute | `tester` | Run build → typecheck → lint → test |
| Verify | orchestrator | All commands pass? |
| Diagnose | `planner` | Analyze failure output, identify root cause |
| Fix | `builder` | Apply targeted fix |

- **Max iterations**: 5
- **Same-failure stop**: 3 identical failures → HARD STOP
- **Goal**: All quality gates pass

### Build Mode (`/build`)
Task implementation loop — implements a feature/fix until requirements are met.

| Step | Agent | Action |
|------|-------|--------|
| Execute | swarm | Plan subtasks → parallel implementation |
| Verify | orchestrator | Requirements satisfied? |
| Diagnose | `planner` | Re-analyze requirements, identify gaps |
| Fix | `builder` | Re-implement missing parts |

- **Max iterations**: Until complete (3 consecutive failures → STOP)
- **Goal**: All acceptance criteria met

## Termination Conditions

| Condition | Action |
|-----------|--------|
| Goal achieved | Exit loop, report success |
| Max iterations reached | HARD STOP, report to user |
| Same failure 3 times | HARD STOP, report to user |
| 3 consecutive failures | HARD STOP, report to user |

## Usage

```
/ralph [task description]           # Generic loop
/qa                                 # QA mode (no args needed)
/build [task description]           # Build mode
```

## Integration

- `/autopilot` uses ralph(QA mode) in Phase 3
- `/qa` is a direct alias for ralph in QA mode
- `/build` is a direct alias for ralph in Build mode
- Standalone via `/ralph` for custom loop tasks
