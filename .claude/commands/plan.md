# /plan

Plan and architect a new feature with detailed implementation steps.

## Usage
```
/plan [feature description]
```

## Behavior
1. Read the `/plan` skill for planning methodology
2. Delegate to **planner** agent (opus, read-only)
3. Interview user about requirements using AskUserQuestion
4. Analyze codebase for existing patterns
5. Evaluate multiple approaches with tradeoffs
6. Output ordered task list with verification criteria
7. Save plan to `.claude/plans/[feature-name].md`
