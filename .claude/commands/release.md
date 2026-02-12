# /release

Automate releases with version management, tagging, and changelog.

## Usage
```
/release [major|minor|patch]
/release --dry-run
```

## Behavior
1. Read the `/git` skill for release workflow
2. Delegate to **manager** agent
3. Determine version bump from commit history (or use explicit argument)
4. Update version files (package.json, pyproject.toml, etc.)
5. Generate changelog from conventional commits
6. Create git tag and GitHub release
7. Requires user confirmation before pushing
