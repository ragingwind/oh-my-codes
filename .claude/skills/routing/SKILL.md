# Routing Skill

Intelligent task routing to the correct specialist agent based on task type, language, and domain.

## Intent Detection

Analyze user input to determine:
1. **Task type**: implementation, review, debug, test, explore, plan, git, refactor
2. **Domain**: frontend, backend, database, data-engineering, infrastructure, DevOps
3. **Language**: TypeScript, Python, Go, Rust, Kotlin, Java
4. **Complexity**: simple (direct), medium (single agent), complex (multi-agent pipeline)

## Routing Table

| Intent | Primary Agent | Support Agent |
|--------|--------------|---------------|
| Analyze / investigate | planner | explorer |
| Plan / design / architect | planner | explorer |
| Build / implement / create | builder | — |
| Review / audit | reviewer | — |
| Test / TDD / QA | tester | builder |
| Debug / fix bug | debugger | explorer |
| Explore / search / map | explorer | — |
| Git / commit / release | manager | — |
| Language / framework questions | builder | — |
| Refactor | builder | reviewer |

## Multi-Agent Coordination

For complex tasks requiring multiple agents:

### Sequential Pipeline
```
agent1 → output → agent2 → output → agent3
```

### Parallel Execution
```
agent1 ─┐
agent2 ─┼→ aggregate results
agent3 ─┘
```

### Team Mode
```
agent1 ←→ agent2 ←→ agent3 (peer-to-peer)
```

## Usage

Routing is automatic. The orchestrator (main conversation) uses this skill implicitly to delegate tasks.

```
/route [task description]  # Explicit routing with explanation
```
