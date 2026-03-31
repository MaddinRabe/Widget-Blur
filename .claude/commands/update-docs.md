---
description: Update all documentation-related files after code changes.
---

After completing any code changes, run this documentation sync pipeline:

## Step 1: Inventory what changed

```bash
git status --short
```

Classify each change and report the inventory before proceeding.

## Step 2: Update documentation files

For each changed component:
- Update relevant README files with accurate descriptions
- Update any API documentation if public interfaces changed
- Update configuration examples if settings changed
- Ensure code comments match the new behavior

## Step 3: Consistency verification

1. **Count consistency** — Verify counts and references are accurate across all docs
2. **Path validation** — Verify all referenced paths point to existing files
3. **Link check** — Verify internal documentation links are not broken

## Step 4: Summary report

Present a summary to the user:

| Item | Status |
|------|--------|
| Files changed | [list] |
| Docs updated | [count] |
| Links verified | pass/fail |
| Consistency check | pass/fail |

Ask the user if they want to commit the documentation changes.
