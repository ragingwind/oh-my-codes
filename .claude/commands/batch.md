# /batch

Parallel autopilot for multiple issues — worktree-isolated concurrent pipelines.

## Usage
```
/batch #12 #15 #18              # Run autopilot for issues
/batch #12 #15 --parallel=3     # Explicit concurrency (max 3)
```

## Behavior
1. Read the `/batch` skill for execution steps and concurrency rules
2. manager creates worktrees (one per issue)
3. Launch parallel autopilot pipelines (default 2, max 3 concurrent)
4. Monitor all pipelines, collect results
5. manager aggregates: create PRs, report status, clean worktrees
6. Report batch summary with per-issue status
