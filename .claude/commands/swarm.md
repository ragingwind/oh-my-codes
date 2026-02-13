# /swarm

Parallel execution with model routing — splits tasks and runs them concurrently.

## Usage
```
/swarm [task description]
```

## Behavior
1. Read the `/swarm` skill for execution rules and model routing
2. Classify task into independent subtasks
3. Route each subtask to optimal agent + model (haiku/sonnet/opus)
4. Launch all subtasks in parallel via Task tool
5. Monitor background tasks, collect results
6. Aggregate and present unified output
