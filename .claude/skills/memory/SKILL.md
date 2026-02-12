# Memory Skill

Persistent memory management across sessions. Save, recall, and organize knowledge.

## Memory Scopes

| Scope | Location | Persists |
|-------|----------|----------|
| Project | `.claude/memory/` | Per project |
| User | `~/.claude/memory/` | Global |
| Session | In-context only | Current session |

## Operations

### Save
Store a finding, pattern, or decision for future reference.
```
/memory save [topic] [content]
```

### Recall
Search and retrieve relevant memories.
```
/memory recall [query]
```

### List
Show all stored memories.
```
/memory list [scope]
```

### Forget
Remove a specific memory entry.
```
/memory forget [topic]
```

## What to Remember

- Stable patterns confirmed across multiple interactions
- Architectural decisions and their rationale
- User preferences for workflow, tools, communication
- Solutions to recurring problems
- Key file paths and project structure
- Debug insights and workarounds

## What NOT to Remember

- Session-specific context (current task, temp state)
- Incomplete or unverified information
- Anything that duplicates CLAUDE.md instructions
- Speculative conclusions from reading a single file

## Memory Format

```markdown
## [Topic]
- **Context**: [when/where this applies]
- **Finding**: [the actual knowledge]
- **Source**: [how this was discovered]
- **Date**: [when recorded]
```

## Auto-Learning

The system automatically captures patterns when:
- A debugging approach succeeds after multiple attempts
- A user corrects the agent's approach
- A build/test fix pattern is discovered
- User explicitly says "remember this"

## Delegation

| Operation | Agent |
|-----------|-------|
| Save/recall | manager |
| Pattern detection | planner |
| Auto-learning | orchestrator |
