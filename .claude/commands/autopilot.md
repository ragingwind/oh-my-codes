# /autopilot

Full autonomous execution from idea to working code.

## Usage
```
/autopilot [task description]
```

For standalone phases, use: `/swarm`, `/qa`, `/build`, `/batch`, `/ralph`.

## Behavior
1. Read the `/autopilot` skill for full pipeline definition
2. Execute pipeline: plan → swarm(build) → ralph(qa) → review → commit
3. Each phase delegates to the appropriate agent/skill
4. Verification gates between each phase
5. Stop on critical failure, report to user
