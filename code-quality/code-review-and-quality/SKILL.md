---
name: code-review-and-quality
description: Sets the standard for reviewing a change, simplifying working code without changing behavior, and answering review feedback. Use when reviewing a PR or diff, answering review comments, or cleaning up hard-to-maintain code. Not a replacement for the built-in /code-review or /simplify commands.
---

# Code Review and Quality

## Approval Standard

Approve when a change clearly improves code health and follows project conventions, even if you would have written it differently. Do not block for perfection. Never approve without evidence of review. "LGTM" with no review behind it is a failure.

## Review Order

1. **Intent.** Read the linked issue, PR description and plan for large changes. Check that the change matches them.
2. **Scope.** About 100 lines is easy. About 300 is acceptable only for one logical change. Over 1000 lines: ask for a split. 10+ files usually means scope creep.
3. **Tests first.** New paths need tests that assert behavior, cover edge cases, and would fail on regression. A bug fix needs a regression test.
4. **Implementation, five axes:**
   - Correctness: matches the spec; null, empty and boundary inputs; error paths, not just the happy path; off-by-one; races; state inconsistency.
   - Readability: names are specific (no bare `data`, `result`, `temp`); no nested ternaries; no no-op `_unused` variables, compatibility shims or `// removed` comments; abstractions justify themselves; fewer lines where that is clearer.
   - Architecture: follows existing patterns; no circular dependencies; duplicated logic shared; abstraction level right.
   - Security: see `security-and-hardening`. Check validated input, no secrets in code, logs or VCS, authorization checked, parameterized SQL, encoded output, external data validated at the boundary. An LLM system prompt must never contain user input; put it in the user message.
   - Performance: N+1 queries; unbounded fetches; missing pagination; sync calls that should be async; large allocations in hot paths. Quantify ("about 50ms per item").
5. **Verification.** Ask what tests ran, whether the build passed, and whether UI changes were checked. Require before/after evidence where behavior changed.

New dependencies: check in order whether the existing stack already solves it, its size, maintenance, known vulnerabilities (run the audit), and license. Prefer the standard library.

## Findings and Severity

Label every comment:

| Label | Meaning |
|---|---|
| no prefix | Required; must be fixed before merge |
| **Critical:** | Blocks merge: security hole, data loss, broken behavior |
| **Nit:** | Optional style point |
| **Optional:** / **Consider:** | Suggestion, not required |
| **FYI** | Information only |

Unlabeled comments are a defect. Comment on code, not people. Push back on clear problems and do not soften a real bug.

## Disputes and Deferred Work

- Resolve disputes in this order: technical facts and data; the style guide; engineering principles; codebase consistency, if it does not degrade health.
- Accept an override only when the author has full context.
- Do not accept "I'll clean it up later". Require cleanup before merge, or a filed bug assigned to the author if truly out of scope.
- A secret found in a diff blocks the merge. Rotate it and remove it from history.

## Handling Feedback (as author)

1. Fix every required and Critical item.
2. Check each finding against the code first. Reviewers, including subagents, can be wrong.
3. Reply to every comment. For a disagreement, give evidence.
4. Re-run tests and build, then report what changed.

## Simplification of Working Code

Use this when code works, tests pass, and it is harder to read than it should be. Do not simplify when the code is already clear, you do not understand it yet, it is performance-critical and the simpler form is measurably slower, or the module is about to be rewritten.

Rules:
1. **Preserve behavior exactly.** Same outputs, errors, side effects and ordering. Existing tests must pass unmodified; if one had to change, you changed behavior. If unsure, do not make the change.
2. **Match project conventions.** Read CLAUDE.md and neighboring code first.
3. **Prefer clarity.** Guard clauses over nesting; named intermediates over dense chains; options or separate functions over boolean flag parameters; if/else over nested ternaries. Keep comments that give the why.
4. **Do not over-simplify.** Keep helpers that name a concept. Do not merge unrelated logic. Line count is not the goal.
5. **Scope to what changed.** No drive-by refactors. Refactoring goes in its own change.

Process:
1. **Chesterton's fence.** Before changing anything, answer: what is its responsibility; what calls it; its edge cases and error paths; which tests define it; why it was written this way (`git blame`). If you cannot answer, read more first.
2. **Find signals:** nesting of 3+ levels; functions over about 50 lines; duplicated blocks of 5+ lines; generic names; dead code; wrappers that add nothing.
3. **One change at a time.** Change, run tests, keep or revert. Never batch untested changes.
4. **Over 500 lines touched:** script it (codemod, sed, AST transform) instead of editing by hand.
5. **Compare before and after.** If the result is harder to read or review, revert.

Dead code: list it (name and location) and ask before deleting. Do not delete silently.

## Finish Checklist

- [ ] Critical and required items resolved, or deferred with written justification
- [ ] Tests pass, build succeeds, linter and formatter pass, no new warnings
- [ ] Nothing removed that weakened error handling
- [ ] No dead code, unused imports or unreachable branches left behind
- [ ] The diff contains only the intended change
- [ ] A short verification note says what changed and how it was checked
