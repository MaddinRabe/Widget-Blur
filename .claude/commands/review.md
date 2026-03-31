---
description: Run a local review/quality check before pushing code changes.
---

Perform quality checks before pushing code changes:

1. **Preparation**: Ensure a clean working tree with only intentional changes. Run `git status --short` and `git diff --stat`.

2. **Code Quality**: Check for syntax errors, lint issues, and type errors in all changed files:
   - Identify changed files: `git diff --name-only HEAD`
   - For each file, review the diff for obvious issues

3. **Security Review**: Scan diffs for secrets, credentials, API keys, or tokens that should not be committed.

4. **Test Verification**: Run any available test suites to ensure nothing is broken.

5. **Documentation**: Check that any new public APIs or significant changes have appropriate documentation.

6. **Summary**: Report all findings. If issues are found, list them with suggested fixes. If everything passes, confirm the code is ready to push.
