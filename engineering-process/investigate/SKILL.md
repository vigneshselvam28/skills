---
name: investigate
description: Debug systematically with root cause analysis. Use when a bug report arrives, when a feature breaks unexpectedly, or when you encounter an error you don't understand. Iron Law: never fix without understanding root cause first.
---

# Investigate

## Overview

Patching symptoms is easy. Fixing root causes is hard and prevents regressions. The Iron Law enforces this: before writing any fix, document the root cause in code/ADR. Every bug has a root cause; find it.

## When to Use

- Any bug report or error
- Unexpected behavior in production
- "It worked yesterday, now it doesn't"

## Iron Law

**You may not implement a fix until you have documented the root cause.**

This prevents "fix the symptom" antipattern. Enforcing it: before you write a line of fix code, describe (in comment or ADR) what went wrong and why.

## The Investigation Workflow

**Phase 1: Gather Symptoms**
- What's the observable failure?
- When did it start? (new code? deployment? environment change?)
- Can you reproduce it?
- Minimal reproducible example (MRE)

**Phase 2: Trace Code Path**
- Where in the code does the failure happen?
- Walk backwards: what called this code?
- Check git log: was this code recently changed?
- Check git blame: who wrote this, when, why?

**Phase 3: Form Hypotheses**
- Rank hypotheses by likelihood (most likely first)
- Test cheapest hypothesis first (reading code, not building/deploying)

**Phase 4: Test Hypotheses**
- For each hypothesis: "If this is true, what would I observe?"
- Design minimal test
- Run test
- Confirm or refute hypothesis

**Phase 5: Document Root Cause**
- Write one-sentence root cause statement
- Include why it happened and why it wasn't caught before
- Document in code comment or ADR

**Phase 6: Fix (Only After Phase 5)**
- Implement minimal fix
- Test: does fix prevent the symptom? Yes.
- Test: does root cause still exist if I remove the fix? No.

## Common Rationalizations

| Rationalization | Why It's Wrong | Correct Behavior |
|---|---|---|
| "Just patch it, we need it shipped" | Patch is temporary; issue recurs | Find root cause first |
| "I'm sure I know what's wrong" | Confidence != accuracy; you're often wrong | Investigate systematically |
| "Investigating takes too long" | No, fixing wrong cause takes longer | Investigate once, fix right |
| "We don't have time for root cause" | Regressions are more expensive | Time-box investigation (1–2 hours), then fix best guess if stuck |

## Red Flags

- **Same bug reported 3+ times**
  - Sign: symptom was fixed, root cause wasn't
  - Fix: investigate all 3 reports, find common root cause

- **Attempted fix made problem worse**
  - Sign: fix was based on misunderstanding
  - Fix: revert, investigate more

- **"Workaround" in code with no comment**
  - Sign: root cause was never documented
  - Fix: find it, add comment, revisit if there's debt to pay

- **Investigating > 8 hours without root cause**
  - Sign: you're stuck or missing context
  - Fix: ask for help, escalate to team lead

## Verification

Before declaring investigation done:
- [ ] Root cause is documented (comment or ADR)
- [ ] Reproduction steps are clear
- [ ] Hypothesis was tested, not guessed
- [ ] Fix is minimal and surgical
- [ ] After fix: original symptom is gone, root cause is confirmed fixed (not just masked)
- [ ] Test added to prevent regression
