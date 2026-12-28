---
name: qa
description: Systematically test a web app for bugs and regressions. Use after major changes, before shipping to production, or when you need confidence that the app works end-to-end.
---

# QA (Quality Assurance)

## Overview

QA is systematic testing of an app in its real environment. Unlike unit tests, QA catches integration issues, UI regressions, and edge cases that pass CI. QA produces a health score: "this app is ready to ship" or "fix these X bugs first."

## When to Use

- After significant feature changes
- Before production deployments
- When confident in code but uncertain about end-to-end behavior
- To catch UI regressions (layout, interactions, accessibility)

## When NOT to Use

- Instead of unit tests (unit tests verify code, QA verifies behavior)
- For every small change (too slow; use fast unit tests instead)

## The QA Workflow

**Phase 1: Scope & Baseline**
- What pages/features changed?
- What's the success criteria? (no new errors, no perf regression, etc.)
- Establish baseline health score (before changes)

**Phase 2: Test & Document**
- Navigate each changed page
- Check for console errors, network errors, accessibility issues
- Interact with forms, buttons, modals
- Document baseline health: console errors, performance baseline, text snapshots

**Phase 3: Triage Issues**
- Rank by severity: critical > high > medium > low
- Critical: blocks core functionality
- High: major feature broken or data loss
- Medium: feature works but is slow or broken in edge case
- Low: cosmetic (typo, layout off by 2px)

**Phase 4: Fix Loop**
- Pick highest-severity issue
- Fix in code
- Commit atomically (one fix per commit)
- Re-verify: does fix resolve the issue?
- Repeat until critical/high bugs are fixed

**Phase 5: Final QA**
- Re-test all fixed areas
- Spot-check unchanged areas (regression check)
- Confirm health score improved

**Phase 6: Ship Report**
- Document: before health, after health, bugs fixed
- Ship readiness verdict: "ready to ship" / "fix these X bugs first"

## Issue Severity Guide

| Severity | Example | Ship Blocked? |
|----------|---------|---------------|
| Critical | Login broken, data loss, core feature doesn't work | Yes |
| High | Feature works 90% but fails on common input | Usually |
| Medium | Feature works but slow, or fails on rare input | No |
| Low | Typo, layout 2px off, minor perf issue | No |

## Common Rationalizations

| Rationalization | Why It's Wrong | Correct Behavior |
|---|---|---|
| "Manual testing is good enough" | Humans miss patterns; same tester same mistakes | Systematic QA catches regressions |
| "Test everything, that's thorough QA" | Infinite time, diminishing returns | Smart scoping: test changed pages + related pages |
| "Ship when bugs are 'acceptably low'" | Vague; subjective | Define explicit thresholds (0 critical/high bugs) |
| "QA slows us down" | No, shipping broken = slower (hotfixes, rollbacks) | QA is cheap insurance |

## Red Flags

- **Same bug found twice in QA**
  - Sign: first fix was incomplete or regression happened
  - Fix: investigate root cause, not just symptom

- **Health score worse after fixes**
  - Sign: fix introduced regression
  - Fix: revert, investigate, fix properly

- **Testing only the happy path**
  - Sign: edge cases and error modes untested
  - Fix: test invalid input, error states, race conditions

- **Console errors ignored**
  - Sign: errors become permanent debt
  - Fix: fix all console errors before shipping

## Verification

Before shipping:
- [ ] All changed pages tested
- [ ] Baseline health score documented (before changes)
- [ ] Severity tier matches impact (critical bugs are actually critical)
- [ ] Each fix is atomic (one fix per commit) and re-verified
- [ ] Health score improved (or at least not regressed)
- [ ] Final QA done (regression check on unchanged areas)
- [ ] Ship readiness verdict documented
