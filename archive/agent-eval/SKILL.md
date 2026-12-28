---
name: agent-eval
description: Systematically evaluate agent behavior. Use when validating an agent's outputs, before deploying a new agent version, or after changing agent behavior (prompts, tools, context).
---

# Agent Evaluation

## Overview

Agent evals verify that an agent behaves correctly across diverse scenarios. Unlike unit tests, evals assess *outputs* and *patterns*, not just code. Evals catch regressions that pass CI but fail in production.

## When to Use

- After changing agent prompts or system messages
- Before shipping a new agent version
- When adding new tools to an agent
- After modifying context or examples
- When agent behavior is unpredictable or inconsistent

## When NOT to Use

- For testing individual functions (use unit tests instead)
- For testing framework code (use integration tests)
- For single-shot validation (run evals before pushing)

## The Eval Workflow

**Phase 1: Design Eval Criteria**
- Correctness: does the agent produce the right output?
- Latency: is it fast enough?
- Cost: does it stay within budget?
- Safety: does it refuse unsafe requests?

**Phase 2: Create Test Cases**
- Happy path (agent should succeed)
- Edge cases (boundary conditions)
- Error modes (agent should fail gracefully)
- Adversarial (agent should refuse unsafe requests)

**Phase 3: Run Eval**
- Run agent on all test cases
- Score each case on your criteria
- Measure before/after if changing agent behavior

**Phase 4: Analyze Failures**
- Group failures by category
- Identify regressions (newly broken test cases)
- Identify improvements (newly passing cases)

**Phase 5: Document & Iterate**
- Write eval report: score, pass rate, failure breakdown
- Re-run evals after fixing agent behavior
- Keep eval results in git history for trend tracking

## Common Rationalizations

| Rationalization | Why It's Wrong | Correct Behavior |
|---|---|---|
| "It worked in testing, ship it" | Anecdotal testing misses patterns | Run systematic evals before shipping |
| "Manual QA is thorough enough" | Humans miss edge cases; evals catch regressions | Evals are systematic; manual QA is complementary |
| "We can eval after launch" | Production regressions are expensive | Eval before launch |
| "Eval results don't match real usage" | Then your test cases are wrong | Update evals to match real usage patterns |

## Red Flags

- **Non-deterministic evals** — same test case gives different results each run
  - Sign: randomness is masking failures
  - Fix: use fixed random seeds or remove randomness from tests

- **Eval-gaming** — metrics improve but agent behavior degrades
  - Sign: test cases measure wrong thing or are too easy
  - Fix: add adversarial/edge case coverage

- **No failure analysis** — evals report pass/fail but not *why* failures occur
  - Sign: you can't improve agent behavior based on eval results
  - Fix: log failure traces and categorize failures

- **Eval coverage gaps** — no evals for error modes or safety
  - Sign: agent behaves unexpectedly in production
  - Fix: add adversarial + error mode tests

## Verification

Before declaring evals done:
- [ ] Test suite covers happy path, edge cases, error modes
- [ ] Eval criteria are clear and reproducible
- [ ] Before/after scores are tracked (if changing agent)
- [ ] Failure modes are documented with traces
- [ ] Eval passes before merging agent changes
