# Skill Consolidation & Redundancy Cleanup

**Date:** 2026-07-18  
**Scope:** Removed 3 redundant skills, consolidated functionality

---

## Deleted Skills (Consolidated)

| Deleted | Rationale | Use Instead |
|---------|-----------|-------------|
| **pr-review** | Subset of code-review-and-quality (PR-specific) | `code-review-and-quality` — covers general + PR contexts |
| **debugging-and-error-recovery** | Overlaps with investigate (addyosmani version redundant) | `investigate` — gstack version, cleaner implementation |
| **cost-aware-llm-pipeline** | Cost optimization = context constraint, not separate concern | `context-engineering` — handles context + cost jointly |

---

## Triggers (Updated)

### Code Review (Unified)
**Old:** `/review` (pr-review), `/code-review` (code-review-and-quality)  
**New:** `/code-review` covers both  
**Phrases:** "review PR", "code review", "review this"

### Investigation (Gstack)
**Old:** `/investigate` (gstack), `/debug` (addyosmani)  
**New:** `/investigate` (gstack)  
**Phrases:** "debug", "what's wrong", "root cause"

### LLM Context & Cost
**Old:** `/context-engineering` (prompt), `/cost-aware-llm-pipeline` (budget)  
**New:** `/context-engineering` handles both  
**Phrases:** "context", "prompts", "token budget", "LLM cost"

---

## Deprecated Skills (Archive Reference)

These skills are removed but documented below for reference:

- **pr-review** (4.0KB) — Now: code-review-and-quality
- **debugging-and-error-recovery** (10.4KB) — Now: investigate
- **cost-aware-llm-pipeline** (5.6KB) — Now: context-engineering

---

## Skills Count

- **Before:** 36 curated skills
- **After:** 33 curated skills  
- **Reduction:** 8.3% (3 skills consolidated)
- **Impact:** ~15KB schema bloat removed, clearer decision tree

---

## Next Steps (Optional)

**Additional consolidations** (not executed, candidate for future):
1. `llm-behavior-guidelines` → merge into `context-engineering`
2. `qa` + `test-driven-development` → could unify testing strategy
3. `autonomous-loops` + `agent-eval` → could unify agent control/testing

(Reserved for when clearer patterns emerge.)
