# Git Skill

Git workflow management including commits, branching, releases, and PR preparation.

## Commit Workflow

### Style Detection
Read 3-5 recent commits to detect project style. Default: conventional commits.

### Conventional Commits Format
```
<type>(<scope>): <description>

[body]

[footer]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `build`, `ci`

### Commit Rules
- Split changes by logical concern (models, routes, tests = separate commits)
- Body starts with uppercase letter
- Check lint before committing (unless WIP)
- Never force-push to main/master
- Never skip pre-commit hooks (no --no-verify)
- Use `--force-with-lease` instead of `--force`

### WIP Commits
Fast commits for work-in-progress:
- Skip linting and testing
- Only commit current changes
- Message: `chore(wip): [description]`

## Branching Strategy

### Feature Branches
```
main → feature/[name] → PR → main
```

### Git Worktrees
For parallel development:
```bash
git worktree add ../project-feature feature/name
```

## Release Workflow

1. Determine version bump (major/minor/patch) from commit history
2. Update version in package.json / pyproject.toml / etc.
3. Generate changelog from conventional commits
4. Create git tag
5. Push tag and create GitHub release

## PR Preparation

1. Rebase on latest main
2. Squash fixup commits
3. Write PR description with:
   - Summary of changes
   - Test plan
   - Screenshots (if UI)

## Usage

```
/git commit          # Smart commit with style detection
/git commit --wip    # WIP commit (skip checks)
/git release         # Create release
/git pr              # Prepare pull request
```

## Delegation

| Task | Agent |
|------|-------|
| Commit | manager |
| Release | manager |
| PR prep | manager + reviewer |
| Branching | manager |
