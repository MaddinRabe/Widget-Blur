---
description: Create a pull request from the current branch.
argument-hint: [target-branch]
---

## Variables

TARGET_BRANCH: $1 (defaults to `main`)
SOURCE_BRANCH: current branch (`git branch --show-current`)

## Workflow

1. Ensure `/review` and `/security-scan` have passed locally.
2. Create the PR:
   - Title: Use a Conventional Commit style title
   - Body: Include a summary with Context, Testing, and any Security results
3. Add appropriate labels if possible.
4. Share the PR link with the user.
