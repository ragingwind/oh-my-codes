# /analyze

Analyze code for architecture, bugs, performance, and security issues.

## Usage
```
/analyze [file, directory, or topic]
/analyze --security [scope]
/analyze --performance [scope]
/analyze --architecture [scope]
```

## Behavior
1. Read the `/review` skill for review methodology
2. Delegate to **planner** agent (opus, read-only) for analysis
3. Return findings with severity ratings and file:line references
