# Quality Rules

Rules governing code quality, testing standards, and verification requirements.

## Code Quality

### Must Follow
- Write robust, testable, and readable code
- Use early return pattern to reduce nesting
- Max nesting depth: 3 levels per function
- Max parameters: 4 per function
- Max conditional branches: 5 per function
- No duplicate code — refactor into shared utilities
- No magic numbers — use named constants
- No `as any`, `eslint-disable`, or `type: ignore` without justification

### Should Follow
- Use subroutines and utility functions for readability
- Single-use variables should be inline expressions
- Module boundaries must be clear (public API vs internals)
- Changes to one module should not cascade to 5+ files

## Testing Standards

### Test-First (TDD)
- MUST write failing tests before implementation
- MUST verify tests fail (RED) before writing code
- MUST verify tests pass (GREEN) after implementation
- MUST verify tests still pass after refactoring

### Coverage Requirements
| Change Type | Required Tests |
|-------------|---------------|
| New feature | Unit + integration + E2E |
| Bug fix | Regression test + E2E |
| API change | Integration + E2E |
| UI change | E2E (browser) |
| Refactor | Existing tests must pass |

### Test Quality
- Tests must be deterministic (no flaky tests)
- Tests must be independent (no shared state)
- Test names describe behavior: "should [behavior] when [condition]"
- Arrange-Act-Assert structure

## Verification Protocol

Before declaring work complete:
1. Code compiles without errors
2. Linter passes with project config
3. All existing tests pass
4. New tests added and passing
5. E2E tests pass for UI changes
6. No security vulnerabilities introduced
7. No debugging code left behind

### Hard Rules
- NEVER claim "done" without running tests
- NEVER skip E2E tests for UI changes
- NEVER leave `console.log`, `debugger`, or temp files
- ALWAYS show test output as proof

## Error Handling

| Level | Strategy |
|-------|----------|
| Entry point | try-catch, handle all errors |
| Business logic | try-catch, transform to domain errors |
| Utilities | throw on invalid state, never swallow |

## Dependency Quality

- Verify no duplicate packages serving same purpose
- Verify packages are actively maintained (< 1 year since last publish)
- Check bundle size impact for frontend dependencies
- Correctly categorize devDependencies vs dependencies
- Use pnpm as package manager for Node/TypeScript projects

## Technical Debt Signals

| Signal | Problem |
|--------|---------|
| Magic numbers | Intent undocumented |
| Type assertions | Type system bypassed |
| eslint-disable | Rule violation not fixed |
| Copy-pasted blocks | Abstraction missing |
| Giant switch/if-else | Strategy pattern needed |
| catch + ignore | Failure silenced |
| Hardcoded URLs/keys | Config not externalized |
