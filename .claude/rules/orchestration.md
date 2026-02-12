# Orchestration Rules

Rules governing multi-agent coordination, parallel execution, and pipeline management.

## Execution Modes

### Sequential (Default)
One agent at a time, output feeds to next.
```
plan → build → test → review → commit
```

### Parallel
Independent tasks run concurrently.
```
lint ──┐
test ──┼→ aggregate
build ─┘
```

### Pipeline
Fixed chain of agents, each transforms the output.
```
agent1(input) → output1 → agent2(output1) → output2 → agent3(output2) → final
```

### Team
Multiple agents work on shared task with coordination.
```
agent1 ←→ orchestrator ←→ agent2
```

## Parallelization Rules

- MUST verify tasks are truly independent before parallelizing
- MUST NOT parallelize tasks that modify the same files
- MUST aggregate results before proceeding to dependent tasks
- Conflicts in parallel results MUST be flagged to user

## Pipeline Rules

- Each step MUST have a verification gate
- Pipeline MUST stop on critical failure (no silent continuation)
- Intermediate results MUST be preserved for debugging
- Pipeline status MUST be visible (use TodoWrite for tracking)

## Cost Optimization

- For model selection per task type, see `CLAUDE.md` Model Selection table
- Prefer parallel execution over sequential when possible
- Compress intermediate outputs to save context

## Progress Tracking

- Use TodoWrite to track multi-step task progress
- Update task status in real-time (pending → in_progress → completed)
- Only one task should be in_progress at a time
- Report progress at each major step

## Failure Recovery

| Failure | Recovery |
|---------|----------|
| Agent timeout | Retry once with same input |
| Agent error | Report error, try alternative approach |
| Build failure | Debug and retry (max 3) |
| Test failure | Fix and retry (max 3) |
| 3 consecutive failures | STOP, report to user |

## Handoff Protocol

When work passes between agents:
1. Previous agent documents what was done and current state
2. Orchestrator provides context to next agent
3. Next agent verifies starting state before proceeding
4. Each handoff includes: what was done, what's next, any blockers
