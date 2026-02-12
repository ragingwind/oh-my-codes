# Review Skill

Comprehensive code review covering spec compliance, security, quality, and performance.

## Two-Stage Review

### Stage 1: Spec Compliance
- Does the code match requirements/plan?
- Are all acceptance criteria met?
- Any missing edge cases?

### Stage 2: Quality & Security
- Code quality (readability, maintainability, complexity)
- Security vulnerabilities (OWASP Top 10)
- Performance issues (N+1 queries, unnecessary renders, memory leaks)
- Type safety and error handling
- Test coverage

## Severity Ratings

| Level | Meaning | Action |
|-------|---------|--------|
| CRITICAL | Security vulnerability, data loss risk | Must fix before merge |
| HIGH | Bug, logic error, missing validation | Must fix before merge |
| MEDIUM | Performance issue, code smell, missing test | Should fix |
| LOW | Style, naming, minor improvement | Optional |
| INFO | Suggestion, alternative approach | For consideration |

## Output Format

```markdown
## Review: [scope]

### Summary
- Critical: N | High: N | Medium: N | Low: N
- Verdict: APPROVE / REQUEST_CHANGES / NEEDS_DISCUSSION

### Findings
1. `file:line` - [SEVERITY] - [category] - [issue]
   Fix: [suggested change]

### Security
- [ ] No SQL injection vectors
- [ ] No XSS vectors
- [ ] No hardcoded secrets
- [ ] Input validation at boundaries
- [ ] Proper authentication/authorization

### Performance
- [ ] No N+1 queries
- [ ] Proper indexing
- [ ] No unnecessary re-renders
- [ ] Efficient algorithms
```

## Delegation

| Phase | Agent | Model |
|-------|-------|-------|
| Spec compliance | reviewer | opus |
| Security review | reviewer | opus |
| Quality + performance | reviewer | opus |

## Usage

```
/review [file or directory or PR]
/review --security [scope]
/review --performance [scope]
```
