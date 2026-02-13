# Orchestration: Agent & Skill Reference by Stage

## Default Sequential Pipeline

```
plan → build → test → review → commit
```

| Stage | Primary Agent | Secondary Agent | Model | Available Tools | Related Skills | Role |
|-------|--------------|----------------|-------|----------------|---------------|------|
| **1. Plan** | `planner` | `explorer` | opus | Read, Grep, Glob, Bash (read-only) | `routing`, `plan` | Code analysis, structure mapping, requirements analysis, architecture design, technical plan |
| **2. Build** | `builder` | — | opus | Read, Write, Edit, Grep, Glob, Bash | `best-practices`, `tdd` | Code implementation, precise changes with minimal diffs |
| **3. Test** | `tester` | `builder` | opus | Read, Write, Edit, Grep, Glob, Bash | `tdd` | Test strategy, test writing/execution, QA |
| **4. Review** | `reviewer` | — | opus | Read, Grep, Glob, Bash (read-only) | `review` | Spec compliance verification, code quality/security audit |
| **5. Commit** | `manager` | — | opus | Read, Write, Edit, Grep, Glob, Bash | `git`, `memory` | Git commits, releases, sync verification |

## Secondary Agents

| Agent | Trigger Condition | Role |
|-------|------------------|------|
| `debugger` | Handoff on build/test failure | Bug reproduction, root cause analysis, fix |

## Execution Mode Combinations

### Parallel — Concurrent independent tasks

```
lint (builder)  ──┐
test (tester)   ──┼→ aggregate
build (builder) ──┘
```

### Pipeline — Sequential transformation chain

```
explorer(search) → planner(design) → builder(implement) → tester(verify)
```

### Team — Collaborative shared task

```
builder ←→ orchestrator ←→ reviewer
```

### Swarm — Parallel execution with model routing

```
orchestrator → classify → route(agent+model) → [N parallel tasks] → aggregate → result
```

See `skills/swarm/SKILL.md` for model routing table and splitting rules.

### Ralph Loop — Execute until goal met

```
loop {
  execute(agent) → verify → fail? → diagnose(planner) → fix(builder) → repeat
}
```

See `skills/ralph/SKILL.md` for modes (QA, Build) and termination conditions.

### QA Loop — Quality verification

```
loop (max 5) {
  tester(build→typecheck→lint→test) → all pass? → EXIT
  → planner(diagnose) → builder(fix) → repeat
}
```

See `skills/qa/SKILL.md`.

### Build Loop — Task implementation

```
loop (until complete) {
  swarm(plan→implement) → requirements met? → EXIT
  → planner(re-analyze) → builder(fix) → repeat
}
```

See `skills/build/SKILL.md`.

### Batch — Parallel autopilot per issue

```
manager(setup) ──→ worktree-12, worktree-15, worktree-18 (sequential)
                   → returns worktree path list
                         │
orchestrator ─────────── ├─ Task(autopilot, cwd=worktree-12) ─┐
                         ├─ Task(autopilot, cwd=worktree-15) ─┼→ parallel
                         └─ Task(autopilot, cwd=worktree-18) ─┘
                                      │
manager(batch commit) ◀── aggregate results, create PRs
```

See `skills/batch/SKILL.md` for worktree rules, handoff contract, and failure recovery.

## Routing Table (Intent → Agent Mapping)

| User Intent | Primary Agent | Secondary Agent |
|-------------|--------------|----------------|
| Analysis / Investigation | `planner` | `explorer` |
| Design / Architecture | `planner` | `explorer` |
| Implementation / Creation | `builder` | — |
| Review / Audit | `reviewer` | — |
| Testing / TDD | `tester` | `builder` |
| Debug / Bug fix | `debugger` | `explorer` |
| Search / Exploration | `explorer` | — |
| Git / Commit / Release | `manager` | — |
| Refactoring | `builder` | `reviewer` |

## Skills Summary (15)

| Skill | Purpose | Used In |
|-------|---------|---------|
| `routing` | Intent detection → automatic agent assignment | All stages (entry point) |
| `plan` | Analysis, deep search, research | Plan |
| `best-practices` | Language/framework/infrastructure guides | Build |
| `tdd` | TDD workflow (RED-GREEN-REFACTOR) | Test, Build |
| `review` | Code review, security audit | Review |
| `git` | Git commits, releases, GitHub automation | Commit |
| `memory` | Cross-session knowledge retention, learning | All stages |
| `parallel` | Parallel execution, pipeline, team coordination | Complex tasks |
| `autopilot` | Full autonomous pipeline (plan → swarm → qa → review → commit) | All stages |
| `system` | Help, diagnostics, HUD, session management | All stages |
| `swarm` | Parallel execution engine with model routing | Build, Autopilot |
| `ralph` | Common loop engine (execute → verify → diagnose → fix) | QA, Build, Autopilot |
| `qa` | Quality verification loop (build/typecheck/lint/test) | QA phase, Autopilot |
| `build` | Task implementation loop (swarm + verify) | Build phase, Autopilot |
| `batch` | Parallel autopilot for multiple issues (worktree-isolated) | Multi-issue workflows |

## Key Principles

1. **Main Conversation is the sole orchestrator** — all delegation originates here
2. **Flat structure** — subagents cannot spawn other subagents
3. **Read-only agents** (`planner`, `reviewer`, `explorer`) — Write/Edit blocked
4. **Writable agents** (`builder`, `tester`, `debugger`, `manager`) — can modify code
5. **Stop after 3 retries** → escalate to user

---

## Agent Handoff Contracts

Stage-by-stage data contracts. Each row shows what the sending agent outputs and what the receiving agent expects.

```
                      ┌──────────────────────────────────────────────────┐
                      │              Data Flow Diagram                   │
                      └──────────────────────────────────────────────────┘

  User Request
       │
       ▼
  ┌─────────┐  intent, mode   ┌──────────┐  Requirements Analysis  ┌──────────┐
  │ Routing │ ──────────────→ │ Planner  │ ─────────────────────→  │ Builder  │
  └─────────┘                 └──────────┘  + Technical Plan        └──────────┘
                                            (tasks + verify steps)       │
                                                                         │ Changes Made
                                                                         │ (file:line)
                                                                         │ + Verification
                                                                         ▼
  ┌─────────┐  Git Summary    ┌──────────┐  Review Summary         ┌──────────┐
  │  User   │ ◀────────────── │ Manager  │ ◀───────────────────── │ Reviewer │
  └─────────┘  + Sync Status  └──────────┘  + Recommendation       └──────────┘
                                             (APPROVE/REQUEST               ▲
                                              CHANGES)                      │
                                                                    Test Report
                                                                    (run/pass/fail)
                                                                    + Coverage Gaps
                                                                            │
                                                                     ┌──────────┐
                                                                     │  Tester  │
                                                                     └──────────┘
```

| From → To | Data Contract | Source |
|-----------|---------------|--------|
| Routing → Planner | User request, selected execution mode | `skills/routing/` |
| Planner → Builder | **Requirements Analysis**: scope, guardrails, acceptance criteria. **Technical Plan**: ordered tasks with `verify:` steps, risks, trade-offs | `agents/planner.md:54-77` |
| Builder → Tester | **Changes Made**: `file:line` with rationale. **Verification**: build/test command → pass/fail | `agents/builder.md:54-64` |
| Tester → Reviewer | **Test Report**: tests run/passed/failed. **Tests Written**: file + behavior count. **Coverage Gaps**: file:line, untested logic, risk level | `agents/tester.md:51-63` |
| Reviewer → Manager | **Review Summary**: files reviewed, issues by severity (CRITICAL/HIGH/MEDIUM/LOW). **Recommendation**: APPROVE / REQUEST CHANGES | `agents/reviewer.md:49-64` |
| Manager → User | **Git Summary**: commit count, style, `git log` verification. **Sync Status**: PASS/FAIL | `agents/manager.md:68-83` |

### Handoff Protocol

Every handoff follows the same 3-step gate (see `rules/orchestration.md:72-76`):

1. Sending agent documents what was done + current state
2. Orchestrator provides context to receiving agent
3. Receiving agent verifies starting state before proceeding

---

## Error Recovery & Escalation

### Decision Tree

```
  Failure detected
       │
       ▼
  ┌─────────────────┐    yes    ┌────────────────────┐
  │ Retry count < 3 │ ────────→ │ Retry same agent   │
  └─────────────────┘           │ with same/alt input │
       │ no                     └────────────────────┘
       ▼
  ┌─────────────────┐    yes    ┌────────────────────┐
  │ Build/test       │ ────────→ │ Handoff to         │
  │ failure?         │           │ debugger agent     │
  └─────────────────┘           └────────────────────┘
       │ no                          │
       ▼                             │ fix found?
  ┌─────────────────┐               │
  │ HARD STOP        │    yes ◀──────┘
  │ Escalate to user │               │ no → escalate
  └─────────────────┘
```

### Failure Catalog by Stage

| Stage | Failure | Recovery | Escalation | Source |
|-------|---------|----------|------------|--------|
| Any | Agent timeout | Retry once with same input | Report to user | `rules/orchestration.md:62-68` |
| Any | Agent error | Try alternative approach | Report to user | `rules/orchestration.md:62-68` |
| Build | Build failure | Debug and retry (max 3) | STOP, report to user | `rules/orchestration.md:62-68` |
| Build | Unrelated test failure | Handoff to `debugger` | Debugger escalates after 3 attempts | `agents/builder.md:39` |
| Test | Production bug found | Handoff to `debugger` | Debugger escalates after 3 attempts | `agents/tester.md:40` |
| Test | Test failure | Fix and retry (max 3) | STOP, report to user | `rules/orchestration.md:62-68` |
| Review | CRITICAL/HIGH issues | REQUEST CHANGES → back to builder | User decides after 3 cycles | `agents/reviewer.md:49-64` |
| Autopilot | Build failure | Re-analyze error, retry (max 3) | STOP, report to user | `skills/autopilot/SKILL.md:66-69` |
| Autopilot | Test failure | Debug with `debugger`, fix, retry | STOP, report to user | `skills/autopilot/SKILL.md:66-69` |
| Autopilot | Review failure | Fix issues, re-review | STOP, report to user | `skills/autopilot/SKILL.md:66-69` |
| QA Loop | Build/typecheck/lint/test failure | planner diagnoses → builder fixes → retry | 5 iterations or 3 identical failures → STOP | `skills/qa/SKILL.md` |
| Ralph Loop | Goal not met | planner diagnoses → builder fixes → retry | Max iterations or 3 consecutive failures → STOP | `skills/ralph/SKILL.md` |
| Build Loop | Requirements not met | planner re-analyzes → builder re-implements | 3 consecutive failures → STOP | `skills/build/SKILL.md` |
| Batch | Pipeline failure | Mark failed, continue other pipelines | All pipelines fail → STOP | `skills/batch/SKILL.md` |

### Debugger Handoff Protocol

**Triggers:**
- Builder: tests fail for unrelated or unknown reasons (`agents/builder.md:39`)
- Tester: production code bug found during testing (`agents/tester.md:40`)

**Input to debugger:** Bug reproduction steps, expected vs actual behavior, relevant file:line references

**Output from debugger** (`agents/debugger.md:49-64`):
- Bug Report (reproduce steps, expected, actual)
- Root Cause (one sentence + file:line)
- Fix (file:line + what changed)
- Regression test requirements → handed back to `tester`

**Return path:** `debugger` → `tester` (for regression test) → `reviewer` (continue pipeline)

### Hard Stop Conditions

Consolidated from `rules/safety.md:46-53` and `rules/orchestration.md:62-68`:

1. Three consecutive failed attempts at the same fix
2. Unexpected file modifications detected
3. Tests failing after a "fix" that should have worked
4. Security vulnerability discovered in existing code
5. Any condition in `rules/safety.md` (force-push, secrets, destructive ops)

---

## End-to-End Walkthrough: "Add JWT Authentication"

### Stage 1: Plan (`planner`)

Routing detects "Design / Architecture" intent → assigns `planner`.

```
## Requirements Analysis
### Scope & Guardrails
- Included: JWT sign/verify, auth middleware, protected routes
- Excluded: OAuth providers, session management
- Risk areas: token expiration handling, secret rotation

### Acceptance Criteria
1. POST /auth/login returns signed JWT
2. Protected routes return 401 without valid token
3. Token expiration returns 403

## Technical Plan
### Tasks
1. Add jsonwebtoken dependency → verify: package.json updated
2. Create auth/jwt.ts (sign/verify) → verify: unit tests pass
3. Create middleware/auth.ts → verify: unit tests pass
4. Protect routes in routes/api.ts → verify: E2E tests pass
```

**Handoff → Builder:** Requirements Analysis + Technical Plan with 4 ordered tasks

### Stage 2: Build (`builder`)

```
## Changes Made
- `src/auth/jwt.ts:1-45`: JWT sign/verify functions with RS256
- `src/middleware/auth.ts:1-32`: Express middleware, extracts Bearer token
- `src/routes/api.ts:12-15`: Added auth middleware to protected routes

## Verification
- Build: `pnpm build` -> pass
- Tests: `pnpm test` -> 12 passed, 0 failed
```

**Handoff → Tester:** Changes Made (3 files) + Verification (build pass, 12 tests pass)

### Stage 3: Test (`tester`)

```
## Test Report
**Tests Run:** 8 | **Passed:** 8 | **Failed:** 0

### Tests Written
- `__tests__/auth/jwt.test.ts` - 3 tests, covering sign/verify/expiry
- `__tests__/middleware/auth.test.ts` - 3 tests, covering valid/invalid/missing
- `__tests__/routes/api.e2e.ts` - 2 tests, covering protected/unprotected

### Coverage Gaps
- `src/auth/jwt.ts:38-45` - token refresh logic - Risk: MEDIUM
```

**Handoff → Reviewer:** Test Report (8/8 pass) + Coverage Gaps (1 MEDIUM)

### Stage 4: Review (`reviewer`)

```
## Code Review Summary
**Files Reviewed:** 3 | **Total Issues:** 1

### By Severity
- CRITICAL: 0 | HIGH: 0 | MEDIUM: 1 | LOW: 0

### Issues
[MEDIUM] JWT secret from environment variable
File: src/auth/jwt.ts:5
Issue: No fallback if JWT_SECRET is undefined — server starts with undefined key
Fix: Add startup validation, throw if missing

### Recommendation
APPROVE (with MEDIUM note for follow-up)
```

**Handoff → Manager:** Review Summary (0 critical, 1 medium) + Recommendation (APPROVE)

### Stage 5: Commit (`manager`)

```
## Git Summary
- Commits: 2 commits created
  - feat(auth): add JWT sign/verify and auth middleware
  - test(auth): add unit and E2E tests for JWT authentication
- Style: conventional commits
- Verification: `git log --oneline -5` confirmed

## Sync Status
PASS — branch up to date, no conflicts
```

**Handoff → User:** Git Summary (2 commits) + Sync Status (PASS)
