# Autopilot Skill

Full autonomous execution from idea to working code. Orchestrates the complete development lifecycle without manual intervention.

## Pipeline

```
Phase 1: PLAN    → planner (opus)    → analysis + implementation plan (user approval)
Phase 2: BUILD   → swarm             → parallel implementation (model-routed)
Phase 3: QA      → ralph (qa mode)   → build/typecheck/lint/test loop
Phase 4: REVIEW  → reviewer (opus)   → code quality + security audit
Phase 5: COMMIT  → manager (sonnet)  → git commits
```

## Delegation Rules

| Phase | Agent/Skill | Model | Parallel? |
|-------|-------------|-------|-----------|
| Plan | planner | opus | No |
| Build | swarm | haiku/sonnet/opus (routed) | Yes |
| QA | ralph (qa mode) | sonnet | Loop |
| Review | reviewer | opus | No |
| Commit | manager | sonnet | No |

See `skills/swarm/SKILL.md` for model routing and `skills/ralph/SKILL.md` for loop engine.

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
```

For standalone execution of individual phases:
- `/swarm [task]` — parallel execution only (Phase 2)
- `/qa` — quality verification only (Phase 3)
- `/build [task]` — implementation loop (Phase 2 + 3)
- `/batch #12 #15` — parallel autopilot per issue

## Failure Handling

- Build failure → re-analyze error, retry build (max 3)
- Test failure → debug with debugger agent, fix, retry
- Review failure → fix issues, re-review
- 3 consecutive failures at any step → STOP, report to user
