# Plan Skill

Feature planning and architecture design. Breaks complex requirements into actionable implementation plans.

## Process

### 1. Requirements Analysis
- Interview user about explicit and implicit requirements
- Identify constraints, dependencies, and risks
- Map affected code areas

### 2. Architecture Design
- Evaluate multiple approaches with tradeoffs
- Select optimal approach with justification
- Define component boundaries and interfaces

### 3. Implementation Plan
- Break into ordered, atomic tasks
- Estimate complexity per task (S/M/L)
- Identify parallelizable work
- Define verification criteria per step

### 4. Plan Output

Save plans to `.claude/plans/` directory.

```markdown
# Plan: [Feature Name]

## Requirements
- [Requirement 1]
- [Requirement 2]

## Approach
[Selected approach with justification]

### Alternatives Considered
| Approach | Pros | Cons | Why Not |
|----------|------|------|---------|

## Tasks
1. [ ] [Task] (S) → verify: [check]
2. [ ] [Task] (M) → verify: [check]
3. [ ] [Task] (L) → verify: [check]

## Risks
- [Risk]: [Mitigation]

## Dependencies
- [External dependency or prerequisite]
```

## Delegation

| Phase | Agent | Notes |
|-------|-------|-------|
| Requirements | planner | Interview user, analyze codebase |
| Architecture | planner | Evaluate approaches |
| Task breakdown | planner | Ordered task list |

## Usage

```
/plan [feature description]
```

## Guidelines

- MUST use AskUserQuestion to clarify ambiguous requirements
- MUST consider existing code patterns before proposing new ones
- MUST identify all files that will be modified
- Plans MUST have verification criteria for every task
- Plans saved to `.claude/plans/[feature-name].md`
