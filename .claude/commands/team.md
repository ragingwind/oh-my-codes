# /team

Multi-agent collaboration — N agents work together on a shared task.

## Usage
```
/team [task description]
/team --agents=3 [task description]
```

For maximum parallelism with model routing, use `/swarm` instead.

## Behavior
1. Read the `/parallel` skill for team execution
2. Analyze task and determine optimal agent composition
3. Split task into subtasks for each agent
4. Run agents in parallel via Task tool
5. Aggregate results, resolve conflicts
6. Present unified output to user
