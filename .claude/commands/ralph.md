# /ralph

Loop engine — repeats execute→verify→diagnose→fix until goal is met.

## Usage
```
/ralph [task description]
```

## Behavior
1. Read the `/ralph` skill for loop pattern and termination rules
2. Define goal and verification criteria from task description
3. Execute loop: run agent → verify → diagnose failure → fix → repeat
4. Track iteration count and failure patterns
5. HARD STOP on: goal met, max iterations, or 3 identical failures
6. Report final status with iteration history
