# /tdd

Test-Driven Development with strict test-first gates.

## Usage
```
/tdd [feature description]
```

## Behavior
1. Read the `/tdd` skill for Red-Green-Refactor cycle
2. Delegate to **tester** agent for test strategy and writing
3. RED: Write failing tests first, verify they fail
4. GREEN: Delegate to **builder** for minimal implementation
5. REFACTOR: Clean up while tests stay green
6. Gate violations are forbidden — no skipping steps
