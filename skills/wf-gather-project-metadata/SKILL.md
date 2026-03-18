---
name: wf-gather-project-metadata
description: Use when creating research or plan documents to gather git commit, branch, repository info.
---

# Gather Project Metadata

Collect metadata for documentation frontmatter.

## What to Gather

- Current timestamp (ISO format)
- Git commit hash
- Git branch name
- Repository name
- Project name (from directory)
- Feature slug

## How to Gather

```bash
# Timestamp
date -u +"%Y-%m-%dT%H:%M:%SZ"

# Git info
git rev-parse HEAD
git rev-parse --abbrev-ref HEAD
git remote get-url origin | sed 's/.*[:/]\(.*\)\.git/\1/'

# Project name
basename $(pwd)
```

## Usage in Documents

Insert gathered metadata into frontmatter:
```yaml
---
date: 2026-03-18T10:30:00Z
git_commit: abc123...
branch: main
repository: gregoryhunt/workflows
---
```
