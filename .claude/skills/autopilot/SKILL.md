# Autopilot Skill

Full autonomous execution from idea to working code. Orchestrates the complete development lifecycle without manual intervention.

## Modes

### Standard Autopilot
Sequential pipeline: plan → build → test → review → commit.

### Ralph (Persistence Loop)
Works on a task until completion with automatic retry and escalation.
- Max 3 retry cycles per step
- Escalates to user after 3 failures
- Tracks progress in memory

### Ultrapilot (Parallel Swarm)
Uses the `/parallel` skill's Swarm mode. See `parallel/SKILL.md` for splitting rules and result aggregation.

### Ecomode (Token-Efficient)
Reduces token usage and compresses output for cost savings.
- Compresses intermediate outputs
- Skips verbose explanations

## Pipeline Steps

```
1. PLAN     → planner agent  → analysis + implementation plan (user approval)
2. BUILD    → builder agent  → code changes
3. TEST     → tester agent   → test results
4. REVIEW   → reviewer agent → review report
5. COMMIT   → manager agent  → git commits
```

## Delegation Rules

| Step | Agent | Parallel? |
|------|-------|-----------|
| Plan | planner | No |
| Build | builder | Yes (per file) |
| Test | tester | Yes (unit/e2e) |
| Review | reviewer | No |
| Commit | manager | No |

For model selection per task type, see `/parallel` skill.

## Verification Gates

Each step must pass before proceeding:
- **Plan**: Codebase analyzed, findings documented, user approval received
- **Build**: Code compiles, no syntax errors
- **Test**: All tests pass (unit + e2e)
- **Review**: No critical/high severity issues
- **Commit**: Conventional commit format, hooks pass

## Usage

```
/autopilot [task description]
/autopilot --mode=ralph [task description]
/autopilot --mode=ultra [task description]
/autopilot --mode=eco [task description]
```

## Failure Handling

- Build failure → re-analyze error, retry build (max 3)
- Test failure → debug with debugger agent, fix, retry
- Review failure → fix issues, re-review
- 3 consecutive failures at any step → STOP, report to user
