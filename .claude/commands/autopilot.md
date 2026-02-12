# /autopilot

Full autonomous execution from idea to working code.

## Usage
```
/autopilot [task description]
/autopilot --mode=ralph [task]    # Persistence loop until done
/autopilot --mode=ultra [task]    # Parallel swarm execution
/autopilot --mode=eco [task]      # Token-efficient mode
```

## Behavior
1. Read the `/autopilot` skill for full pipeline definition
2. Execute pipeline: plan → build → test → review → commit
3. Each step delegates to the appropriate agent
4. Verification gates between each step
5. Stop on critical failure, report to user
