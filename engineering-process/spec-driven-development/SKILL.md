---
name: spec-driven-development
description: Writes a spec, plan and ordered task list before coding, then builds in thin verified slices. Use when starting a project or feature, requirements are vague, a change spans several files, or an architectural decision is needed. Not for single-line fixes or typos.
---

# Spec-Driven Development

## When

Use for new projects or features, unclear requirements, changes across several modules, architectural decisions, or work that would take more than about 30 minutes. Skip single-line fixes and changes whose requirements are fully fixed.

Four phases: Specify, Plan, Tasks, Implement. Get approval for the spec and plan together, in one step, then build to the end without asking again. If the user has already said what to build and to go ahead, state your assumptions and start.

## Phase 1: Specify

1. List assumptions first under `ASSUMPTIONS I'M MAKING:` and ask for correction. Never silently fill in an ambiguous requirement.
2. Turn vague goals into testable criteria. Example: "make it faster" becomes LCP under 2.5s, initial data load under 500ms, CLS under 0.1. Ask the human to confirm the targets.
3. Write `spec.md` in the repo and commit it. Sections: Objective, Tech Stack (with versions), Commands (full commands with flags), Project Structure, Code Style (one real snippet), Testing Strategy, Boundaries, Success Criteria, Open Questions.
4. Boundaries have three tiers:
   - Always: run tests before commits, validate inputs.
   - Ask first: schema changes, new dependencies, CI config changes.
   - Never: commit secrets, edit vendor directories, remove failing tests without approval.

## Phase 2: Plan

Write a plan the human can approve or reject. Cover components and dependencies, implementation order, risks with mitigations, what can run in parallel, and checkpoints.

- Write no code while planning. The output is a plan document.
- Map dependencies bottom-up: schema, types and validation, endpoints, client, UI.
- Slice vertically. Each task delivers one working path, for example "user can create a task: schema + API + UI". Do not build all the schema, then all the API, then all the UI.
- Put high-risk tasks early so they fail fast.
- Size tasks: 1-2 files is small, 3-5 medium, 5-8 large. Split anything larger than that. Also split when a task needs more than about 2 hours of agent work, has more than 3 acceptance bullets, touches two independent subsystems, or has "and" in its title.
- Add a checkpoint after every 2-3 tasks: tests pass, build clean, core flow works end-to-end.
- Parallel only independent slices, tests for already-built features, and docs. Migrations and shared state run in sequence. Define a shared API contract before parallel work on both sides.

## Phase 3: Tasks

Each task has this form:

```
- [ ] Task: <description>
  - Depends on: <task numbers or None>
  - Acceptance: <testable conditions>
  - Verify: <exact command, build, or manual check>
  - Files: <paths; no more than about 5>
```

Order by dependency, not by importance. Every task needs acceptance criteria and a verify step.

## Phase 4: Implement

Run one task at a time. For each increment:

1. Implement the smallest complete piece.
2. Write or run its test.
3. Run the project's test, build, typecheck and lint commands (for example `npm test`, `npm run build`, `npx tsc --noEmit`, `npm run lint`).
4. Commit with a descriptive message.
5. Move on. Do not start the next slice while the current one is failing.

Rules:

- Simplest correct version first. No abstraction until a third use case demands it. Three similar lines beat a premature helper.
- Touch only what the task requires. Do not clean adjacent code, reorder imports in untouched files, or add unrequested features. Put unrelated findings in a `NOTICED BUT NOT TOUCHING` list and ask whether to make tasks for them.
- One logical change per increment. Keep refactors out of feature commits.
- Keep the build compiling and existing tests passing between increments.
- Unfinished features sit behind a flag that defaults off. New behavior defaults to conservative, opt-in options.
- Stay rollback-friendly. Do not delete and replace the same code in one commit. Every migration needs a rollback migration.
- Slicing choice: vertical by default; contract-first when backend and frontend proceed in parallel (types or OpenAPI first); risk-first when one integration could sink the rest (prove it first).
- When handing a slice to an agent, state what is in scope, what is out of scope, and which commands to run.
- Re-run a verification command only after the code it checks has changed.

Keep the spec alive: if a decision or scope changes, update the spec first, then implement.

## Red Flags

- Code written with no written requirements or task list.
- Features or architecture decisions not written in any spec or task.
- Over 100 lines written without running tests.

## Finish Checks

- Spec covers all core sections, with testable success criteria and defined Boundaries.
- The spec and plan were approved, or the user had already told you to go ahead.
- Every task has acceptance criteria and a verify step.
- No task touches more than about 5 files; checkpoints exist between phases.
- Each increment was tested and committed. Full test suite passes, build is clean, no uncommitted changes remain.
