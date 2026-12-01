
---
name: Git Commit Rules
description: Use when creating, reviewing, or editing Git commits.
---

# Git Commit Convention

All commit messages MUST follow Conventional Commits.

## Format

<type>(<scope>): <subject>

## Allowed types

- feat: New feature
- fix: Bug fix
- refactor: Code restructuring
- perf: Performance improvement
- docs: Documentation
- style: Formatting changes
- test: Add or update tests
- build: Build system or dependencies
- ci: CI/CD changes
- chore: Maintenance
- revert: Revert previous commit

## Rules

1. Write commit messages in English.
2. Use imperative mood.
3. Keep the subject under 72 characters.
4. Use lowercase type and scope.
5. Do not end the subject with a period.
6. Keep the message to one line unless explicitly requested.
7. Describe the actual changes, not the intention.
8. Never claim changes that were not implemented.

## Examples

feat(api): add user authentication
fix(dns): resolve timeout during DoH requests
refactor(config): simplify environment loading
docs(readme): update installation instructions
perf(database): optimize location queries

## Before committing

1. Inspect git diff.
2. Check for unintended files.
3. Verify relevant tests.
4. Generate a commit message matching these rules.
5. Never commit or push without explicit user approval.
