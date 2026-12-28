---
name: test-driven-development
description: Drives code changes with a failing test first and proves bug fixes with a reproduction test; also runs a QA pass on a web app before shipping. Use when implementing logic, fixing a bug, changing behavior, or checking a web app end-to-end before release. Not for pure config or docs changes.
---

# Test-Driven Development and QA

## The Cycle

1. **Red.** Write a test for the new behavior. Run it. It must fail, and fail for the expected reason. A test that passes immediately proves nothing.
2. **Green.** Write the minimum code to pass. No extra features.
3. **Refactor.** Clean up names, duplication and structure. Run the tests after each step.

## Bug Fixes (Prove-It)

1. Write a test that reproduces the bug. Run it and confirm it fails.
2. Fix the bug.
3. Confirm the new test passes.
4. Run the full suite to check for regressions.

Do not start by changing the code. For a complex bug, a subagent can write the reproduction test without seeing the fix. Then verify the test fails, implement the fix, and verify it passes.

## Test Levels

- Small (most tests, milliseconds): pure logic, no I/O, no network, no database.
- Medium (seconds): localhost only; API tests with a test database; component tests.
- Large (minutes): end-to-end, benchmarks, staging. Limit to critical user flows.

Choose by what the code crosses: pure logic gets a unit test; a boundary (API, database, file system) gets an integration test; a critical flow gets an end-to-end test. Aim for roughly 80% small, 15% medium, 5% large.

Browser-visible changes also need runtime checks. Use the `browser-testing-with-playwright` skill, which covers Chrome DevTools MCP checks.

## Writing Tests

- Assert on outcomes (returned state, stored data), not on which internal methods were called.
- Prefer real code. Order of preference: real implementation, fake (in-memory), stub, mock. Mock only at boundaries that are slow, non-deterministic, or have side effects (external APIs, email).
- Keep each test self-contained and readable. Duplicate setup when it keeps each test clear; do not hide the input behind shared helpers.
- One behavior per test. Name it as a specification, for example `sets completedAt when task is completed` or `is idempotent for an already-completed task`. Avoid names like "works" or "test 3".
- Structure as arrange, act, assert.
- Each test sets up and tears down its own state. Tests must pass alone and in any order.
- Use snapshots sparingly; review every change to them.
- Do not test framework or third-party behavior.

## Anti-Patterns to Avoid

- Tests tied to implementation details.
- Flaky tests (timing, order). Fix or understand them; do not skip them.
- Mocking everything, so the tests pass and production breaks.
- Skipping or disabling tests to get a green suite.
- Tests that pass on the first run with no visible failure check. Confirm they can fail.

## Running Tests

- Run the targeted test first, then the suite. Report the test count; zero tests run is not a pass.
- Re-run a command only after the code it covers has changed.
- Follow the machine limits: one heavy test process at a time.

## QA of a Web App

Use before shipping or after major changes. Unit tests verify code; QA verifies the running app. Do not use QA as a substitute for unit tests or for every small change.

1. **Scope.** List changed pages and related pages. Set success criteria: no new errors, no performance regression.
2. **Baseline.** Before changing anything, record console errors, network errors, performance numbers and key text on each page.
3. **Test.** Visit each page. Exercise forms, buttons and modals. Test invalid input, error states and empty states, not only the happy path. Check accessibility basics.
4. **Triage** by severity:
   - Critical: core function broken, login broken, data loss. Blocks ship.
   - High: feature fails on common input. Usually blocks ship.
   - Medium: slow, or fails on rare input. Does not block.
   - Low: cosmetic. Does not block.
5. **Fix loop.** Fix the highest severity first, one fix per commit. Re-verify each one. A bug found twice means the first fix was incomplete; find the root cause.
6. **Final QA.** Re-test every fixed area and spot-check unchanged areas. If the health score got worse, revert and redo the fix.
7. **Ship report.** Before and after health, bugs fixed, and a verdict: "ready to ship" or "fix these X bugs first". Ship only with zero critical and zero high bugs.

Zero console errors and zero warnings are the target before shipping. Fix warnings; do not label them "known issues".

## Red Flags

- Code written with no tests.
- Bug fix with no reproduction test.
- "All tests pass" with no tests actually run.
- Skipped or disabled tests.
- Testing only the happy path.

## Finish Checks

- Every new behavior has a test; every bug fix has a test that failed before the fix.
- Full test suite passes; no tests skipped or disabled.
- Test names describe the behavior.
- For web apps: changed pages tested, baseline recorded, zero critical or high bugs, verdict written.
