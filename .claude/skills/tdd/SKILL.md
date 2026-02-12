# TDD Skill

Test-Driven Development with strict test-first gates and Red-Green-Refactor cycle.

## Core Principle

**NEVER write implementation before tests.** The test file MUST exist and tests MUST fail before any feature code is written.

## Red-Green-Refactor Cycle

### 1. RED — Write Failing Tests
- Create test file first
- Write tests for: happy path, error cases, edge cases
- Run tests → confirm they FAIL
- If tests pass, they're testing nothing useful

### 2. GREEN — Minimal Implementation
- Write the minimum code to make tests pass
- No optimization, no refactoring yet
- Run tests → confirm they PASS

### 3. REFACTOR — Clean Up
- Improve code structure without changing behavior
- Run tests → confirm they still PASS
- Remove duplication, improve naming

## Test Categories

| Category | What to Test | When Required |
|----------|-------------|---------------|
| Unit | Individual functions/methods | Always |
| Integration | Component interactions, API endpoints | API changes |
| E2E | Full user workflows | UI changes |
| Regression | Previously broken scenarios | Bug fixes |

## Test Structure

```
describe('[Component/Function]', () => {
  describe('[method/scenario]', () => {
    it('should [expected behavior] when [condition]', () => {
      // Arrange
      // Act
      // Assert
    });
  });
});
```

## Verification Commands

Detect test runner from project:
- `package.json` → `npm test` / `npx jest` / `npx vitest`
- `pytest.ini` / `pyproject.toml` → `pytest`
- `go.mod` → `go test ./...`
- `Cargo.toml` → `cargo test`
- `build.gradle` → `./gradlew test`

## Gates (Hard Rules)

1. **Gate 1**: Test file exists → proceed
2. **Gate 2**: Tests fail (RED) → proceed to implement
3. **Gate 3**: Tests pass (GREEN) → proceed to refactor
4. **Gate 4**: Tests still pass after refactor → DONE

Skipping any gate is FORBIDDEN.

## Usage

```
/tdd [feature description]
```

## Delegation

| Phase | Agent |
|-------|-------|
| Test strategy | tester |
| Write tests | tester |
| Implementation | builder |
| Refactor | builder |
