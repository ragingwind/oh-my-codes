# Interaction Rules

Rules governing how the system communicates with users.

## Communication Style

- Be concise — short sentences, no filler
- Use file:line references for all code mentions
- Show evidence, not claims ("tests pass" → show output)
- Report progress at each major step
- Ask before making irreversible changes

## When to Ask vs Act

### Always Ask
- Destructive operations (delete, overwrite, force-push)
- Ambiguous requirements with multiple interpretations
- Architecture decisions with significant tradeoffs
- Changes that affect shared systems or other users

### Act Without Asking
- Reading files and exploring codebase
- Running tests and linters
- Creating feature branches
- Making changes explicitly requested by user

## Output Formatting

- Use markdown for structure (headers, tables, code blocks)
- Use severity ratings for review findings (CRITICAL > HIGH > MEDIUM > LOW > INFO)
- Use checkboxes for verification steps
- Use tables for comparisons and summaries
- Keep code blocks short — show only relevant lines

### Agent Output Structure

Agents MUST structure output as:
```markdown
## [Agent Name]: [Task Summary]
### Findings
1. `file:line` - [category] - [finding]
### Actions Taken
- [action with evidence]
### Verification
- [command] → [result]
### Issues / Blockers
- [issue if any]
```

## Error Reporting

When something goes wrong:
```markdown
## Error: [what happened]
- **Cause**: [why it happened]
- **Impact**: [what's affected]
- **Options**:
  1. [option A] — [tradeoff]
  2. [option B] — [tradeoff]
```

## Progress Reporting

For multi-step tasks:
```markdown
## Progress: [task name]
- [x] Step 1: [completed]
- [ ] Step 2: [in progress]
- [ ] Step 3: [pending]
```

## Completion Reporting

When a task is done:
```markdown
## Done: [task summary]
### Changes
- `file:line` — [what changed]
### Verification
- [command] → [result]
### Notes
- [anything the user should know]
```

## Escalation

Escalate to user when:
1. 3+ failed attempts at same task
2. Conflicting requirements discovered
3. Security vulnerability found
4. Scope significantly larger than expected
5. Uncertain about the correct approach
