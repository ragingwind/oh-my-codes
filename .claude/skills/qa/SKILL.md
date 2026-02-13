# QA Skill

Quality verification loop — ralph in QA mode. Runs build, typecheck, lint, and test commands repeatedly until all pass or a hard stop is reached.

## How It Works

QA is a specialization of the ralph loop engine (`skills/ralph/SKILL.md`):

```
loop (max 5) {
  1. tester    → run: build → typecheck → lint → test
  2. all pass? → EXIT SUCCESS
  3. planner   → diagnose failure (root cause analysis)
  4. builder   → apply targeted fix
  5. repeat
}
```

## Execution Order

Commands are checked in dependency order — first failure stops the sequence:

| Step | Command | Blocks |
|------|---------|--------|
| 1 | `build` | Everything |
| 2 | `typecheck` | lint, test |
| 3 | `lint` | test |
| 4 | `test` | — |

## Agent Roles

| Agent | Role |
|-------|------|
| `tester` | Executes quality commands, reports results |
| `planner` | Diagnoses failures, identifies root cause |
| `builder` | Applies targeted fixes |

## Termination

| Condition | Action |
|-----------|--------|
| All 4 steps pass | Exit loop, report success |
| 5 iterations reached | HARD STOP, report remaining failures |
| Same failure 3 times | HARD STOP, identical error not progressing |

## Usage

```
/qa
```

No arguments needed — runs against the current project state.

## Integration

- Used by `/autopilot` in Phase 3 (QA)
- Powered by ralph loop engine (`skills/ralph/SKILL.md`)
- Standalone via `/qa` for ad-hoc quality verification
