# Parallel Skill

Parallel execution engine for running independent tasks concurrently with result aggregation.

## Execution Modes

### Parallel Tasks
Run independent work units concurrently via the Task tool:
```
Task A ─┐
Task B ─┼→ Aggregate → Final Result
Task C ─┘
```

### Pipeline (Sequential)
Chain agents where each output feeds the next:
```
Agent 1 → output → Agent 2 → output → Agent 3 → Final Result
```

### Team (Collaborative)
Multiple agents work together with shared context:
```
Agent 1 ←→ Agent 2 ←→ Agent 3
         shared context
```

### Swarm (Ultrapilot)
Maximum parallelism — split task into N independent subtasks:
```
Orchestrator → split → [N agents in parallel] → merge → result
```

## Task Splitting Rules

A task can be parallelized when subtasks are:
- **Independent**: No data dependencies between them
- **Idempotent**: Safe to retry without side effects
- **Isolated**: Each operates on different files/resources

Do NOT parallelize when:
- Tasks have sequential dependencies
- Tasks modify the same files
- Order of execution matters

## Result Aggregation

### Merge Strategies
| Strategy | When to Use |
|----------|-------------|
| Concatenate | Independent reports (review + test results) |
| Deduplicate | Multiple searches for same information |
| Priority merge | Conflicting recommendations (use highest severity) |
| Summary | Large outputs that need compression |

### Conflict Resolution
When parallel agents produce conflicting results:
1. Flag the conflict
2. Present both findings to user
3. Let user decide (or use higher-authority agent)

## Model Selection

For model selection per task type, see `CLAUDE.md` Model Selection table.

## Usage

```
/parallel [task1] [task2] [task3]    # Run tasks in parallel
/pipeline [agent1] [agent2] [agent3] # Sequential pipeline
/team [task] --agents=N              # Collaborative team
```

## Delegation

The orchestrator (main conversation) manages parallel execution directly using the Task tool. No single agent owns parallelism — it's a coordination pattern.
