# Batch Skill

Parallel autopilot for multiple issues — runs isolated autopilot pipelines concurrently, each in its own worktree.

## How It Works

```
1. SETUP     → manager (1회 호출, 순차 생성)
   ├─ git worktree add ../batch-issue-12 -b batch/issue-12
   ├─ git worktree add ../batch-issue-15 -b batch/issue-15
   └─ git worktree add ../batch-issue-18 -b batch/issue-18
   → 반환: [{ issue: #12, worktree: "../batch-issue-12" }, ...]

2. LAUNCH    → orchestrator fires parallel autopilot per worktree
   ├─ Task(autopilot, cwd=../batch-issue-12)
   ├─ Task(autopilot, cwd=../batch-issue-15)
   └─ Task(autopilot, cwd=../batch-issue-18)

3. MONITOR   → track progress across all pipelines

4. WRAPUP    → manager (1회 호출)
   ├─ aggregate results, create PRs
   ├─ git worktree remove ../batch-issue-12
   ├─ git worktree remove ../batch-issue-15
   └─ git worktree remove ../batch-issue-18
```

## Worktree Rules

| Rule | Value |
|------|-------|
| Path | `../batch-issue-{number}` (프로젝트 루트의 형제 디렉토리) |
| Branch | `batch/issue-{number}` |
| Creation | **순차** — `.git` lock 공유로 병렬 생성 금지 |
| Cleanup | Wrapup에서 `git worktree remove` 순차 실행 |

## Execution Steps

| Step | Agent | Action | Output |
|------|-------|--------|--------|
| Setup | `manager` (1회) | N개 워크트리 순차 생성 + 이슈 컨텍스트 fetch | 워크트리 경로 목록 |
| Launch | orchestrator | 워크트리 경로 목록으로 병렬 autopilot 발사 | background task IDs |
| Monitor | orchestrator | task 완료 추적, 결과 수집 | per-issue 결과 |
| Wrapup | `manager` (1회) | PR 생성, 결과 집계, 워크트리 정리 | batch report |

## Handoff: Setup → Launch

manager(setup) 완료 시 orchestrator에 반환하는 데이터:

```json
{
  "worktrees": [
    { "issue": "#12", "path": "../batch-issue-12", "branch": "batch/issue-12" },
    { "issue": "#15", "path": "../batch-issue-15", "branch": "batch/issue-15" },
    { "issue": "#18", "path": "../batch-issue-18", "branch": "batch/issue-18" }
  ]
}
```

orchestrator는 이 목록을 순회하며 `Task(autopilot, cwd=path)`를 병렬 발사한다.

## Concurrency

| Setting | Default | Max |
|---------|---------|-----|
| Parallel pipelines | 2 | 3 |

Each pipeline is fully isolated in its own worktree — no file conflicts possible.

## Agent Roles

| Agent | Role |
|-------|------|
| `manager` | Worktree creation/cleanup, PR creation, result aggregation |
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
| 워크트리 생성 실패 (1개) | 해당 이슈 skip, 성공한 워크트리만으로 계속 진행 |
| 워크트리 전체 생성 실패 | HARD STOP, 생성된 워크트리 정리 후 보고 |
| 이슈 fetch 실패 | 해당 이슈 skip, 나머지 계속 진행 |
| 기존 워크트리 충돌 | `git worktree prune` 후 재시도 (1회) |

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
```

## Integration

- Each pipeline runs a full `/autopilot` cycle
- Worktree isolation via `git worktree` (managed by `manager`)
- Uses swarm + ralph internally (via autopilot)
