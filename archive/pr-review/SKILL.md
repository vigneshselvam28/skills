---
name: pr-review
description: Review pull requests for correctness, security, and scope alignment. Use before merging any PR, especially code that touches auth, SQL, LLM integration, or core infrastructure.
---

# PR Review

## Overview

Code review catches bugs, security issues, and scope drift that pass CI. A good review balances speed (don't block launches) with rigor (don't ship regressions).

## When to Use

- Before merging any PR
- Before deploying to production
- After significant changes to critical paths (auth, payments, databases, LLM integration)

## The Review Workflow

**Step 1: Understand Intent**
- Read PR title and description
- Check linked issue/ticket
- Read the plan (if change is large): is this PR aligned with plan?
- Are commits clean and squashed, or do they tell a story?

**Step 2: Scope Check**
- Does the PR do one thing, or many?
- Ideal: PR changes <= 400 lines
- Bad: PR changes 1000+ lines (split it)
- Does it include scope creep (additional features, cleanups not in issue)?

**Step 3: Security Audit**
Focus on high-risk areas:

- **SQL Safety**: parameterized queries (no string concat)
  ```python
  # Good
  cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
  
  # Bad
  cursor.execute(f"SELECT * FROM users WHERE id = {user_id}")
  ```

- **LLM Trust Boundary**: no user input in system prompts
  ```python
  # Good: user input isolated
  response = client.messages.create(
      system="You are a helpful assistant.",
      messages=[{"role": "user", "content": user_input}]
  )
  
  # Bad: user input in system prompt
  response = client.messages.create(
      system=f"You are a helpful assistant. Context: {user_input}",
      ...
  )
  ```

- **Authentication**: checks happen at route boundaries, not assumed
- **Authorization**: role checks before sensitive operations
- **Secrets**: no API keys, passwords, tokens in code

**Step 4: Code Quality Review**
- Does it follow project conventions?
- Are error messages helpful?
- Are there comments explaining *why*, not *what*?
- Tests: are new code paths covered?

**Step 5: Final Verdict**
- Approve: merge with confidence
- Request Changes: specific, actionable feedback
- Comment: non-blocking observations

## Common Rationalizations

| Rationalization | Why It's Wrong | Correct Behavior |
|---|---|---|
| "Tests pass, ship it" | Tests don't catch trust boundary violations or SQL injection | Run security audit separately |
| "Only review the diff, not the context" | Without context, you miss scope drift and architectural issues | Read issue, plan, and full context |
| "Review takes too long, just merge" | One SQL injection = incident, downtime, data loss | Review security checklist every time |
| "Designer/PM can catch issues later" | Production bugs are expensive | Design review, code review, then QA |

## Red Flags

- **PR changes 10+ files**
  - Sign: likely scope creep or missing squash
  - Fix: request split into focused PRs, or clarify scope

- **No tests added for new code**
  - Sign: untested code path
  - Fix: request tests before merging

- **LLM-generated code with no edits**
  - Sign: not reviewed, likely has issues
  - Fix: request detailed review or rewrite

- **SQL concat instead of parameterized query**
  - Sign: SQL injection vulnerability
  - Fix: block merge, request rewrite

- **New environment variables without defaults**
  - Sign: will break on deploy if env vars not set
  - Fix: request defaults, document in README

- **Credentials or secrets in diff**
  - Sign: secret now in git history
  - Fix: block merge, request rotation of secret, use git-secret or similar

## Verification

Before approving PR:
- [ ] Intent is clear (linked issue, description, plan if needed)
- [ ] Scope is focused (related changes only, no scope creep)
- [ ] Security checklist: SQL safe, LLM boundaries, auth checks, no secrets
- [ ] Tests added/updated for new code
- [ ] Code style consistent with project
- [ ] Performance impact understood (no N+1 queries, no large payloads)
- [ ] Ready to ship: merge approved
