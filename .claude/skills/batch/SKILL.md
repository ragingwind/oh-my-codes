# Batch Skill

Parallel autopilot for multiple issues — runs isolated autopilot pipelines concurrently, each in its own worktree.

## How It Works

```
1. SETUP     → manager(setup) — create worktrees sequentially
   ├─ git worktree add ../batch-issue-12 -b batch/issue-12
   ├─ git worktree add ../batch-issue-15 -b batch/issue-15
   └─ git worktree add ../batch-issue-18 -b batch/issue-18
   → returns: [{ issue: #12, worktree: "../batch-issue-12" }, ...]

2. LAUNCH    → orchestrator fires parallel autopilot per worktree
   ├─ Task(autopilot, cwd=../batch-issue-12)
   ├─ Task(autopilot, cwd=../batch-issue-15)
   └─ Task(autopilot, cwd=../batch-issue-18)

3. MONITOR   → track progress across all pipelines

4. COMMIT    → manager(batch commit)
   └─ aggregate results, create PRs
```

## Worktree Rules

| Rule | Value |
|------|-------|
| Path | `../batch-issue-{number}` (sibling directory of project root) |
| Branch | `batch/issue-{number}` |
| Creation | **Sequential** — `.git` lock shared, parallel creation forbidden |
| Cleanup | **Manual** — user runs `git worktree remove` after reviewing results |

## Execution Steps

| Step | Agent | Action | Output |
|------|-------|--------|--------|
| Setup | `manager`(setup) | Create N worktrees sequentially + fetch issue context | worktree path list |
| Launch | orchestrator | Fire parallel autopilot per worktree path | background task IDs |
| Monitor | orchestrator | Track task completion, collect results | per-issue results |
| Commit | `manager`(batch commit) | Create PRs, aggregate results | batch report |

## Handoff: Setup → Launch

Data returned by manager(setup) to orchestrator on completion:

```json
{
  "worktrees": [
    { "issue": "#12", "path": "../batch-issue-12", "branch": "batch/issue-12" },
    { "issue": "#15", "path": "../batch-issue-15", "branch": "batch/issue-15" },
    { "issue": "#18", "path": "../batch-issue-18", "branch": "batch/issue-18" }
  ]
}
```

Orchestrator iterates this list and fires `Task(autopilot, cwd=path)` in parallel.

## Handoff: Autopilot → Manager(batch commit)

Data passed to manager(batch commit) on all autopilot completions:

```json
{
  "results": [
    { "issue": "#12", "status": "PASS", "branch": "batch/issue-12", "worktree": "../batch-issue-12", "files_changed": [...] },
    { "issue": "#15", "status": "PASS", "branch": "batch/issue-15", "worktree": "../batch-issue-15", "files_changed": [...] },
    { "issue": "#18", "status": "FAIL", "branch": "batch/issue-18", "worktree": "../batch-issue-18", "error": "Build failure" }
  ]
}
```

Manager creates PRs and aggregates results based on this data. Worktree cleanup is left to the user.

## Concurrency

| Setting | Default | Max |
|---------|---------|-----|
| Parallel pipelines | 2 | 3 |

Each pipeline is fully isolated in its own worktree — no file conflicts possible.

## Agent Roles

| Agent | Role |
|-------|------|
| `manager`(setup) | Worktree creation, issue context fetch |
| `manager`(batch commit) | PR creation, result aggregation |
| `planner` | Per-issue planning (inside each autopilot) |
| `builder` | Per-issue implementation (inside each autopilot) |
| `tester` | Per-issue testing (inside each autopilot) |
| `reviewer` | Per-issue review (inside each autopilot) |

## Termination

| Condition | Action |
|-----------|--------|
| All pipelines complete | Aggregate results, report |
| Pipeline fails | Mark failed, continue others, report at end |
| All pipelines fail | HARD STOP, report all failures |

## Setup Failure Recovery

| Failure | Recovery |
|---------|----------|
| Single worktree creation fails | Skip that issue, continue with successful worktrees |
| All worktree creations fail | HARD STOP, cleanup created worktrees, report |
| Issue fetch fails | Skip that issue, continue with remaining |
| Existing worktree conflict | `git worktree prune` then retry once |

## Usage

```
/batch #12 #15 #18              # Run autopilot for 3 issues
/batch #12 #15 --parallel=3     # Explicit concurrency
```

## Output

```markdown
## Batch Results

| Issue | Status | PR | Notes |
|-------|--------|----|-------|
| #12 | PASS | #101 | Feature implemented |
| #15 | PASS | #102 | Bug fixed |
| #18 | FAIL | — | Build failure after 3 retries |

To cleanup worktrees:
git worktree remove ../batch-issue-12
git worktree remove ../batch-issue-15
git worktree remove ../batch-issue-18
```

## Integration

- Each pipeline runs a full `/autopilot` cycle
- Worktree isolation via `git worktree` (managed by `manager`)
- Uses swarm + ralph internally (via autopilot)
