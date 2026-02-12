# System Skill

System setup, initialization, configuration, and project management utilities.

## Capabilities

### Project Initialization
Set up oh-my-codes in a new project:
- Create `.claude/` directory structure
- Generate initial CLAUDE.md
- Detect project stack and configure relevant agents
- Set up contexts for the project type

### Deep Init
Comprehensive project analysis and documentation:
- Map full architecture
- Document entry points, APIs, data models
- Generate dependency graph
- Create ARCHITECTURE.md

### Session Management
Save and restore session context:
- Snapshot current work state
- Switch between project contexts
- Resume previous sessions

### Agent & Skill Audit
Validate system integrity:
- Check all agent frontmatter is valid
- Verify skill references exist
- Ensure no orphan references
- Count components match documentation

### Status Display (HUD)
Show current state:
- Active agent and mode
- Task progress
- Parallel operations
- Memory usage

### Monitoring
OpenTelemetry console monitoring:
- Track token usage
- Monitor agent performance
- Log delegation patterns

## Usage

```
/setup              # Initialize oh-my-codes in current project
/setup --deep       # Deep initialization with full analysis
/help               # Show available commands and agents
/lists              # List all commands, agents, skills
/cancel             # Cancel running operations
```

## Delegation

| Task | Agent |
|------|-------|
| Setup | manager |
| Deep init | explorer + planner |
| Session mgmt | manager |
| Audit | manager |
| Status | orchestrator |
