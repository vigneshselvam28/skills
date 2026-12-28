---
name: documentation-and-adrs
description: Rules for recording decisions in ADRs, documenting public APIs and keeping READMEs, changelogs and agent rules files current. Use when making an architectural decision, changing a public API or user-facing behavior, shipping a feature, or writing project docs.
---

# Documentation and ADRs

Document the why: context, constraints, alternatives and trade-offs. The code already shows the what.

## When to Write

- **Write an ADR** before choosing a framework, library or major dependency; designing a data model or schema; selecting an auth strategy; choosing an API style (REST, GraphQL, tRPC); choosing build, hosting or infrastructure; or making any decision that is costly to reverse.
- **Update docs in the same change** when a public API or user-facing behavior changes.
- **Skip** obvious code, comments that restate code, and throwaway prototypes.

## ADR Steps

1. Store it in `docs/decisions/` with the next sequential number (ADR-001, ADR-002, ...).
2. Write these sections:
   - **Status:** Proposed, Accepted, Superseded by ADR-XXX, or Deprecated.
   - **Date.**
   - **Context:** requirements and constraints that force the choice.
   - **Decision:** one clear statement.
   - **Alternatives considered:** each with pros, cons and the reason it was rejected.
   - **Consequences:** what becomes easier, harder, or needs follow-up.
3. Lifecycle: PROPOSED, then ACCEPTED, then SUPERSEDED or DEPRECATED. Never delete an ADR. When a decision changes, write a new ADR that references and supersedes the old one.

## Code Comments

- Comment the why. Explain non-obvious intent, such as why a rate-limit window resets on a boundary rather than a fixed schedule.
- Document gotchas where they bite: call-order requirements, hydration or SSR constraints, and a link to the relevant ADR.
- Do not comment self-explanatory code. Do not restate what the code does.
- Do not leave TODOs for work you can do now. Do not leave commented-out code; delete it, because git has history.

## Public APIs

- Document each public function or type with its parameters, return value, errors it can raise, and one usage example.
- For REST APIs, commit an OpenAPI spec alongside the code. List each response status, including 422.

## README Must Cover

1. One-paragraph description of what the project does.
2. Quick start: clone, install dependencies, copy `.env.example` to `.env`, run the dev server.
3. Commands table: dev, test, build, lint.
4. Architecture overview that links to the ADRs.
5. Contributing: standards and PR process.

## Changelog

For each release, add a version and date, then group lines under Added, Fixed and Changed. Reference the issue or PR number on each line.

## Docs for Agents

- **CLAUDE.md and rules files:** record project conventions so agents follow them. Update them when conventions change.
- **Specs:** keep them current so agents build the right thing.
- **ADRs:** stop agents from re-deciding settled questions.
- **Inline gotchas:** warn agents off known traps.
- **Never put secrets in docs.** Name the secret store item instead: Keychain on the Mac, Docker secrets on the Pi.

## Finish Checklist

- [ ] An ADR exists for each significant decision
- [ ] README covers quick start, commands and architecture
- [ ] Each public function documents parameters, return, and errors
- [ ] Gotchas sit inline where they matter
- [ ] No commented-out code remains
- [ ] Rules files reflect current conventions
- [ ] No secrets or real credentials in any doc
