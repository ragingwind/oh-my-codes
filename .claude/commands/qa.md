# /qa

Quality verification loop — build, typecheck, lint, test until all pass.

## Usage
```
/qa
```

## Behavior
1. Read the `/qa` skill for execution order and termination rules
2. Run ralph loop in QA mode (max 5 iterations)
3. tester executes: build → typecheck → lint → test
4. On failure: planner diagnoses, builder fixes, repeat
5. HARD STOP on: all pass, 5 iterations, or 3 identical failures
6. Report final quality gate status
