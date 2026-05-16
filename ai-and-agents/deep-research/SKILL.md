---
name: deep-research
description: Conduct systematic research on complex topics. Use when you need to deeply understand a topic, synthesize findings from multiple sources, or build a mental model before implementing.
---

# Deep Research

## Overview

Research that yields one source or surface-level summaries is brittle. Deep research involves multiple sources, cross-validation, and synthesis into a coherent model. The output is a mental model you can defend.

## When to Use

- Learning a new framework or architecture
- Understanding a complex bug or design decision
- Researching a library or tool before committing to it
- Building mental model before implementing something new

## When NOT to Use

- For quick lookups (Google suffices)
- For trivial questions with obvious answers

## The Research Workflow

**Phase 1: Define Scope**
- What's the core question?
- What are the constraints? (time, complexity budget)
- What counts as "understanding"?
- Success criteria: "I can explain this to someone else" / "I can implement this" / "I can design with this"

Example scope: "Understand async/await in Python: how it works, common pitfalls, when to use vs threads"

**Phase 2: Identify Sources**
- Official documentation (primary)
- Tutorial/guide articles (secondary)
- Source code (if library)
- Real examples (production code or examples)
- Papers or RFCs (if theoretical)

Aim for 3–5 independent sources, not all from the same author.

**Phase 3: Extract Knowledge**
- Read each source, take notes
- Record: key concepts, examples, warnings, gotchas
- Flag disagreements between sources ("source A says X, source B says NOT X")

**Phase 4: Synthesize**
- Identify common themes across sources
- Build unified mental model
- Document assumptions and areas of disagreement
- Write explanation in your own words

**Phase 5: Identify Gaps**
- What's still unclear?
- What contradictions exist?
- Which sources did you trust most? Why?
- Return to Phase 2 for sources that fill gaps

## Common Rationalizations

| Rationalization | Why It's Wrong | Correct Behavior |
|---|---|---|
| "One doc is enough" | Docs are incomplete, often outdated | Consult 3+ independent sources |
| "Read everything, then think" | Overload, synthesis doesn't happen | Synthesize as you go; iterate |
| "External opinions are unreliable" | Wrong, cross-validation builds confidence | Compare sources; disagreements signal important nuances |
| "Deep research takes too long" | Fast research skips understanding, costs more in bugs/rework | Time-box research (1–2 days), then decide if deeper needed |

## Red Flags

- **Perfect agreement across all sources**
  - Sign: you're in an echo chamber (all sources cite each other)
  - Fix: find independent sources, look for criticisms

- **No contradictions or disagreements**
  - Sign: you're not reading critically
  - Fix: ask "what are the tradeoffs?" or "what are the limitations?"

- **Synthesis reads like quotes strung together**
  - Sign: you haven't formed your own model
  - Fix: rewrite synthesis in your own words without looking at sources

- **Research goes > 3 days without decisions**
  - Sign: analysis paralysis
  - Fix: time-box, synthesize what you have, move forward

## Verification

Before using research to make decisions:
- [ ] At least 3 independent sources consulted
- [ ] Key concepts explained in your own words
- [ ] Disagreements between sources noted
- [ ] Gaps identified (what's still unclear)
- [ ] Can explain to someone else
- [ ] Success criteria from Phase 1 met
