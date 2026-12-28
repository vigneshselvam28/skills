---
name: source-research
description: Learns an unfamiliar library, API or codebase from primary sources before writing code against it. Use when writing framework or library code whose version matters, choosing a third-party API or service, or taking on a deep codebase or bug whose design is unclear. Not for quick factual lookups or version-independent code.
---

# Source Research

## 1. Pin the version

Skip this skill when correctness does not depend on a version: renames, typos, moving files, plain loops and data structures.

1. Read the dependency file for exact versions: package.json, pyproject.toml or requirements.txt, go.mod, Cargo.toml, Gemfile, composer.json.
2. If the version is missing or ambiguous, ask. The version decides which pattern is correct.
3. State the name and version you found before writing code.

## 2. Fetch primary sources

1. Fetch the page for the specific feature, not the homepage or the whole docs site. Use docs for the detected version.
2. Authority order:
   1. Official docs.
   2. Official blog, changelog and migration guides.
   3. Web standards (MDN, web.dev, WHATWG).
   4. Compatibility data (caniuse, node.green).
3. Never cite as primary: Stack Overflow, blogs, tutorials, AI-generated summaries, or your own memory.
4. For a library, prefer its docs (context7 or the project's own docs). Read the source only when the docs are silent, and take signatures from the code.
5. For an unfamiliar codebase, read its tests and one production example of the pattern before the design notes.
6. Note deprecation warnings and migration guidance on each page you fetch.
7. Confirm a URL resolves before you cite it.

## 3. Cross-check

1. Use 3 to 5 independent sources, not sources from one author or sources citing each other. A source that cites another is not a second source.
2. Record each claim with its source. Flag disagreements explicitly ("A says X, B says not X"). Do not average them.
3. If official sources conflict (migration guide vs API reference), test which one works against the detected version.
4. Time-box research to 1 to 2 days. Then decide with what you have.

## 4. Implement against the fetched docs

1. Use signatures from the fetched docs, not from memory. Use the current pattern and never a deprecated one.
2. If the docs do not cover something, mark it UNVERIFIED in the code and in your reply.
3. If the docs conflict with existing project code, present both options (docs pattern vs codebase pattern) and ask which to use. Do not choose silently.

## 5. Cite

1. Cite every framework-specific decision with a full URL. Use the anchor when the page has one.
2. Quote the passage when it supports a non-obvious decision.
3. For platform features, include browser or runtime support data.
4. If no official doc exists, write: "UNVERIFIED: no official documentation found; based on training data; verify before production use." Do not hedge with "I think"; cite it or flag it.

## 6. Choose an external API

Use when the user needs an outside data source or service.

1. Fetch the README of the public-apis list: `curl -s https://raw.githubusercontent.com/public-apis/public-apis/master/README.md`. The repo has no entries.json; the README table holds name, description, auth and HTTPS.
2. Search name and description for keywords first, then category. If results are few, broaden to adjacent categories. If 20 or more match, return the top 10 and say more exist. If the request is vague, ask what data or service is needed.
3. Score: exact name match +10; description keyword +5; category match +3; HTTPS +2; no auth +2; well-known +1. Sort descending.
4. Return a table: Rank | API | Category | Description | Auth | HTTPS | Rate limit | Docs. Write "Check docs" when the rate limit is unknown. Under the table, give one line per top result on why it ranked there.
5. For the top 3, give the base URL, one curl example and any official SDK.
6. If a docs link is dead, mark it with a warning sign and point to the list repo.

## Finish check

- Versions taken from the dependency file.
- Official pages fetched for every framework-specific choice.
- Every citation is a full, resolving URL.
- Conflicts surfaced, not resolved silently.
- Anything unverified is marked UNVERIFIED.
