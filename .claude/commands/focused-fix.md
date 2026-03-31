---
description: Deep-dive repair of a feature or module using a structured 5-phase protocol.
argument-hint: <feature-or-module-path>
---

Follow this 5-phase protocol to systematically repair the target feature: `$ARGUMENTS`

## Phase 1: SCOPE

Identify all files, entry points, and internal components of the target feature.

## Phase 2: TRACE

Map dependencies flowing both into and out of the feature across the codebase.

## Phase 3: DIAGNOSE

Examine code, runtime behavior, tests, logs, and configuration. Assign risk levels and confirm root causes with supporting evidence.

**Critical rule: No repairs may begin until diagnosis is complete.**

## Phase 4: FIX

Address issues sequentially: dependencies -> types -> logic -> tests -> integration. Validate after each change. Escalate if problems cascade.

## Phase 5: VERIFY

Execute all feature tests and consumer tests. Document the changes made and present a summary to the user.
