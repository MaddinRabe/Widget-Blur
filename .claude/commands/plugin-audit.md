---
description: Run a comprehensive audit on a directory or module.
argument-hint: <path-to-audit>
---

Execute an 8-phase audit on the target: `$ARGUMENTS`

## Phase 1: Discovery
Validate directory structure, extract metadata, identify components (scripts, references, configs), and detect the module's category.

## Phase 2: Structure
Validate required files and directory layout. Auto-fix missing fields and directories where possible.

## Phase 3: Quality
Score code quality. Flag areas below acceptable thresholds and suggest improvement roadmaps.

## Phase 4: Scripts
Test all scripts in the target directory. Verify they execute without errors. Require user approval for external dependencies.

## Phase 5: Security
Perform security auditing. Zero tolerance for CRITICAL or HIGH findings. Report issues without auto-fixing.

## Phase 6: Configuration
Validate JSON/YAML configuration files, version numbers, and settings integrity.

## Phase 7: Ecosystem
Verify integration with the broader project — imports, cross-module dependencies, and documentation references.

## Phase 8: Summary & Verdict

- All phases passing: **PASS**
- Warnings only: **PASS WITH WARNINGS**
- Any blocker (structure fail, script failure, security issues, invalid config): **FAIL**

Present the full audit report to the user.
