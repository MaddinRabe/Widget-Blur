---
description: Run a security scan gate before pushing.
---

1. Scan for committed secrets in the working tree and recent commits:
   - Check for API keys, tokens, passwords, private keys in staged/changed files
   - Review `.gitignore` to ensure sensitive files are excluded

2. Audit dependencies for known vulnerabilities (if dependency files exist):
   - Check package managers (npm, pip, gradle, etc.) for security advisories

3. Review code changes for common security issues:
   - Injection vulnerabilities (SQL, command, XSS)
   - Hardcoded credentials
   - Insecure configurations
   - Missing input validation at system boundaries

4. Report all findings with severity levels (CRITICAL, HIGH, MEDIUM, LOW).

5. After a clean pass, confirm the code is safe to push. If issues are found, list remediation steps.
