# /review

Comprehensive code review with severity ratings.

## Usage
```
/review [file, directory, or PR]
/review --security [scope]
/review --performance [scope]
```

## Behavior
1. Read the `/review` skill for two-stage review methodology
2. Delegate to **reviewer** agent (opus, read-only)
3. Stage 1: Spec compliance check
4. Stage 2: Quality, security, and performance audit
5. Return findings with CRITICAL/HIGH/MEDIUM/LOW/INFO ratings
