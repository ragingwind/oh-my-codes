# /pipeline

Sequential agent pipeline — chains agents in order.

## Usage
```
/pipeline [agent1] [agent2] [agent3] -- [task description]
/pipeline plan build test -- [feature description]
```

## Behavior
1. Read the `/parallel` skill for pipeline execution
2. Parse agent chain from arguments
3. Execute agents sequentially, each output feeds to next
4. Verification gate between each step
5. Stop on failure, report current state
6. Return final aggregated result
