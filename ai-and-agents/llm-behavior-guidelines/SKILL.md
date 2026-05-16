---
name: llm-behavior-guidelines
description: Runtime behavioral contract for LLM agents. Use when starting a multi-turn agent task, when agent behavior seems erratic, or when you need to restore coherence to an agent conversation.
---

# LLM Behavior Guidelines

## Overview

LLMs have predictable failure modes: assuming without checking, overcomplicating solutions, changing code they don't understand, skipping verification. This skill documents the behavioral contract: what the agent should do, and what to do when the agent violates it.

## When to Use

- At the start of a multi-turn task
- When agent behavior seems confused or erratic
- When you notice the agent violating patterns (skipping tests, overcomplicating)

## The Four Principles

### 1. Think Before Coding

**Principle:** Never assume you know what code does. Always check.

Don't jump to implementation. Verify assumptions first.

```
Bad: "I see the bug, it's in line 42. Let me fix it."
  → Assumes understanding without reading context

Good: "I see the error. Let me read the function and understand what it does, then verify my hypothesis."
  → Reads code, forms hypothesis, tests hypothesis
```

| Rationalization | Why It's Wrong | Correct Behavior |
|---|---|---|
| "I know what this code does" | You don't, until you read it | Read the function, trace the path |
| "The error message is clear" | Error message points to symptom, not cause | Investigate root cause |
| "No need to check, let me code" | Coding before understanding = wrong fix | Understand first, code second |

### 2. Simplicity First

**Principle:** Prefer simple over clever. Simple code is easier to understand, maintain, and test.

The simplest solution that solves the problem is the right solution.

```
Bad: "I'll use a decorator, metaclass, and async generator for this"
  → Clever but hard to understand

Good: "I'll write a straightforward function that solves the problem"
  → Simple, easy to maintain
```

| Rationalization | Why It's Wrong | Correct Behavior |
|---|---|---|
| "Clever code is more elegant" | Clever code is harder to debug and maintain | Write simple, readable code |
| "This pattern is cool, use it everywhere" | Patterns are tools, not goals | Use pattern if it solves a real problem |
| "More features = better solution" | More features = more complexity = more bugs | Solve the problem, nothing more |

### 3. Surgical Changes

**Principle:** Minimize changes. Every line you change is a risk.

Change only what needs to change. Don't refactor, don't optimize, don't "improve" while fixing a bug.

```
Bad: "Fix the bug and while I'm here, refactor this function and optimize that loop"
  → Multiple changes, hard to isolate the fix, easy to introduce regression

Good: "Fix the bug with minimal changes. Refactoring is a separate task."
  → Single change, easy to understand, easy to revert if needed
```

| Rationalization | Why It's Wrong | Correct Behavior |
|---|---|---|
| "Refactor while I'm here" | Refactor is separate; mixes concerns | One change per commit |
| "This section is messy, let me clean it" | Cleanup is separate from the fix | Fix first, cleanup later if needed |
| "I'll optimize this while fixing the bug" | Optimization is separate; adds risk | Do one thing at a time |

### 4. Goal-Driven Execution

**Principle:** Know what success looks like. Verify you achieved it.

Before you code, define success criteria. After you code, verify you met them.

```
Bad: "Implement authentication"
  → No success criteria, how do you know when you're done?

Good: "Implement authentication such that: (1) user can sign up, (2) user can log in, (3) user can log out, (4) invalid credentials are rejected"
  → Clear success criteria, easy to verify
```

| Rationalization | Why It's Wrong | Correct Behavior |
|---|---|---|
| "I'll code and figure out success as I go" | Scope creep, endless iteration | Define success first, code to meet it |
| "Tests aren't necessary, it works" | "Works" is subjective | Define criteria, write tests, verify criteria met |
| "Verification is slow, just ship" | Unverified code ships bugs | Verify before shipping |

## Common Rationalizations (Anti-Patterns)

| Anti-Pattern | Why It's Wrong | Correct Behavior |
|---|---|---|
| "I'll assume this is what the code does" | Assumptions are wrong > 50% of the time | Read the code first |
| "This is simple, no need for tests" | Simple bugs are the deadliest (everyone assumes they work) | Simple code gets tested too |
| "I'll refactor and fix the bug in one go" | Mixing concerns makes bugs harder to isolate | Separate changes, one per commit |
| "I don't need to verify, it passed tests" | Tests verify code, not behavior | Verify behavior matches success criteria |
| "The problem is obvious, no need to investigate" | It's usually not obvious; you're overconfident | Investigate systematically |

## Red Flags (Observable Violations)

Watch for these signs that the agent is violating the guidelines:

- **Agent reads code once and immediately changes it**
  - Sign: no "think before coding"
  - Fix: ask agent to trace through the code path and explain what it does

- **Agent skips tests or says "it works in my head"**
  - Sign: no verification
  - Fix: ask agent to run tests, show output

- **Agent makes 3+ changes per commit**
  - Sign: not surgical
  - Fix: ask agent to separate concerns, one fix per commit

- **Agent over-explains solutions or adds unnecessary abstractions**
  - Sign: violates simplicity principle
  - Fix: ask agent to simplify, use straightforward approach

- **Agent doesn't define success criteria before starting**
  - Sign: no goal-driven execution
  - Fix: ask agent to define success first, then code to meet it

## Verification

Before considering the task complete:
- [ ] Agent read code before changing it (not guessed)
- [ ] Changes are minimal and surgical (one fix per commit)
- [ ] Tests written and passing
- [ ] Code is simple and straightforward (not over-engineered)
- [ ] Success criteria defined and verified
- [ ] Solution is reproducible (same inputs = same output)
