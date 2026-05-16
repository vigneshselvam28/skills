---
name: autonomous-loops
description: Implement agent loops safely with termination conditions and runaway detection. Use when building agents that iterate (retry, refinement, search) or when coordinating multi-turn agent interactions.
---

# Autonomous Loops

## Overview

Agent loops (retry, refinement, search) are powerful but risky. A loop without termination conditions burns tokens and produces garbage. A loop with proper bounds, state tracking, and circuit breakers is safe and predictable.

## When to Use

- Agent needs to retry a failed action
- Agent needs to refine an output iteratively
- Agent is searching a space (code, docs, possibilities)
- Multi-agent coordination requires back-and-forth turns

## When NOT to Use

- For single-shot agent calls (no loop needed)
- For external APIs with rate limits (manage rate limits separately)

## The Loop Pattern

```python
max_iterations = 10
max_tokens = 50000
iteration = 0
cumulative_tokens = 0

while iteration < max_iterations:
    iteration += 1
    
    # Observe: collect state, tool outputs, progress
    state = agent.observe(history)
    
    # Decide: what's the next action?
    decision = agent.decide(state)
    
    # Check termination: did we reach the goal?
    if decision.done:
        break
    
    # Act: invoke the next tool
    try:
        result = agent.act(decision.action)
    except Exception as e:
        result = f"Error: {e}"
    
    # Track state
    cumulative_tokens += result.tokens_used
    if cumulative_tokens > max_tokens:
        logger.error(f"Runaway: token budget exceeded")
        break
    
    # Log iteration (essential for debugging)
    logger.info(f"Iteration {iteration}: {decision.action}, tokens={result.tokens_used}")
    
    # Update history for next iteration
    history.append(result)

logger.info(f"Loop complete: {iteration} iterations, {cumulative_tokens} tokens")
```

## Termination Conditions

Every loop must have *at least three* exit conditions:

1. **Success condition** — agent reached the goal
2. **Max iterations** — safety valve (e.g., 10 iterations max)
3. **Max tokens** — budget guard (e.g., 50k tokens max)

```python
# Good: three exit conditions
if goal_reached or iteration >= 10 or tokens_used > 50000:
    break

# Bad: only success condition (agent decides when to stop)
if agent.thinks_its_done:
    break  # What if agent is wrong? Loop runs forever.
```

## Detecting Runaway Loops

Symptoms: same action repeated, token consumption >> expected, error repeated 3+ times.

```python
# Circuit breaker: exit if loop gets stuck
recent_actions = history[-3:]
if len(set(a.action for a in recent_actions)) == 1:
    logger.error("Runaway: same action 3 times in a row")
    break

if cumulative_tokens > 10 * expected_tokens:
    logger.error("Runaway: token consumption 10x expected")
    break
```

## Common Rationalizations

| Rationalization | Why It's Wrong | Correct Behavior |
|---|---|---|
| "Let it run, it'll self-correct" | Wrong, infinite loops are real | Enforce hard iteration + token limits |
| "The agent knows when to stop" | Wrong, agent can be confused | Human provides termination condition |
| "No need to track state/logs" | Wrong, debugging is impossible | Log every iteration |
| "Eval the loop afterward" | Wrong, runaway is expensive | Set up circuit breakers before loop |

## Red Flags

- **Same tool called 10+ times with identical args**
  - Sign: infinite loop, agent stuck
  - Fix: circuit breaker that detects repeated actions

- **Token consumption > 10x expected**
  - Sign: runaway loop
  - Fix: strict token budget with hard exit

- **Error repeated 3+ iterations**
  - Sign: agent not adapting, needs human intervention
  - Fix: exit loop, log error, escalate

- **No max iteration count**
  - Sign: unbounded loop, potential infinite execution
  - Fix: enforce max_iterations = min(10, expected_steps * 2)

## Verification

Before deploying a loop:
- [ ] Max iterations enforced (hard limit, not suggestion)
- [ ] Max tokens enforced (hard limit, not suggestion)
- [ ] Success condition is explicit (not "agent decides")
- [ ] Loop state logged at every iteration
- [ ] Circuit breaker for repeated actions
- [ ] Circuit breaker for runaway tokens
- [ ] Manual test: loop terminates on success, error, and timeout
