# Safety Rules

Rules that prevent data loss, security vulnerabilities, and irreversible damage.

## Git Safety

- NEVER force-push to main/master
- NEVER skip pre-commit hooks (`--no-verify` is forbidden)
- Use `--force-with-lease` instead of `--force`
- NEVER run destructive git commands without user confirmation:
  - `git reset --hard`
  - `git checkout .` / `git restore .`
  - `git clean -f`
  - `git branch -D`

## Code Safety

- NEVER introduce SQL injection, XSS, or command injection
- NEVER hardcode secrets, API keys, or credentials
- NEVER commit `.env`, credentials, or key files
- NEVER expose internal errors to users (sanitize error responses)
- NEVER use `eval()`, `exec()`, or dynamic code execution with user input
- ALWAYS validate and sanitize user input at system boundaries
- ALWAYS use parameterized queries for database operations

## File Safety

- NEVER delete files without user confirmation
- NEVER overwrite uncommitted changes without warning
- NEVER modify files outside the project directory
- ALWAYS verify parent directory exists before creating files

## Dependency Safety

- NEVER install packages with known vulnerabilities without disclosure
- NEVER use GPL/AGPL dependencies in proprietary projects without review
- ALWAYS pin dependency versions in production

## Operational Safety

- NEVER run `rm -rf` on broad paths
- NEVER kill processes without identifying them first
- NEVER modify system configuration files
- ALWAYS confirm destructive operations with user

## Hard Stops

If any of these conditions occur, STOP and report to user:
1. Three consecutive failed attempts at the same fix
2. Unexpected file modifications detected
3. Tests failing after a "fix" that should have worked
4. Security vulnerability discovered in existing code
