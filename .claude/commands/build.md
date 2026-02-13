# /build

Task implementation loop — plan, implement via swarm, verify, repeat until done.

## Usage
```
/build [task description]
```

## Behavior
1. Read the `/build` skill for execution steps and termination rules
2. Run ralph loop in Build mode
3. planner breaks task into subtasks with acceptance criteria
4. swarm executes subtasks in parallel (agent + model routing)
5. Verify acceptance criteria, on failure: re-analyze and re-implement
6. HARD STOP on: all criteria met or 3 consecutive failures
