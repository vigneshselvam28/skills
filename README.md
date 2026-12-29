# Skills

18 engineering skills for Claude Code. This repository is the only source: `~/.claude/skills/<name>` links to the
folder here, so an edit takes effect without copying.

| Skill | Use it for | Merged from |
|---|---|---|
| [agent-engineering](ai-and-agents/agent-engineering/SKILL.md) | Designs, bounds, evaluates and budgets LLM agent loops, prompts and API pipelines. | autonomous-loops, agent-eval, context-engineering, llm-behavior-guidelines, cost-aware-llm-pipeline |
| [mcp-builder](ai-and-agents/mcp-builder/SKILL.md) | Builds MCP (Model Context Protocol) servers that expose external APIs to LLMs as well-designed tools, in TypeScript or Python (FastMCP). |  |
| [source-research](ai-and-agents/source-research/SKILL.md) | Learns an unfamiliar library, API or codebase from primary sources before writing code against it. | deep-research, source-driven-development, api-finder |
| [api-and-interface-design](code-quality/api-and-interface-design/SKILL.md) | Rules for designing stable APIs, module boundaries and type contracts that are hard to misuse. |  |
| [code-review-and-quality](code-quality/code-review-and-quality/SKILL.md) | Sets the standard for reviewing a change, simplifying working code without changing behavior, and answering review feedback. | code-simplification, pr-review |
| [security-and-hardening](code-quality/security-and-hardening/SKILL.md) | Rules for writing security-sensitive code that handles untrusted input, authentication, sessions, secrets, storage, uploads or third-party calls. |  |
| [documentation-and-adrs](documentation/documentation-and-adrs/SKILL.md) | Rules for recording decisions in ADRs, documenting public APIs and keeping READMEs, changelogs and agent rules files current. |  |
| [investigate](engineering-process/investigate/SKILL.md) | Finds the root cause of a bug, failing test, broken build or unexpected error before any fix. | debugging-and-error-recovery |
| [project-lifecycle](engineering-process/project-lifecycle/SKILL.md) | Decides whether work needs a new project, and how one is named, set up, kept independent, maintained and retired. |  |
| [performance-optimization](engineering-process/performance-optimization/SKILL.md) | Finds and fixes measured performance bottlenecks in web front ends and backend services. |  |
| [shipping-and-launch](engineering-process/shipping-and-launch/SKILL.md) | Sets up CI quality gates and runs production launches for non-Foundry projects, with feature flags, staged rollout thresholds, rollback plans and post-launch checks. | ci-cd-and-automation |
| [spec-driven-development](engineering-process/spec-driven-development/SKILL.md) | Writes a spec, plan and ordered task list before coding, then builds in thin verified slices. | planning-and-task-breakdown, incremental-implementation |
| [frontend-ui-engineering](frontend/frontend-ui-engineering/SKILL.md) | Builds production UI with design tokens, a shared component library, simple state, WCAG 2.1 AA accessibility, responsive breakpoints, and loading, empty and error states. | design-system |
| [docker-patterns](infrastructure/docker-patterns/SKILL.md) | Builds small, reproducible Docker images with multi-stage builds, layer caching, non-root users, and linux/arm64 builds for the Raspberry Pi 4B. |  |
| [fastapi-patterns](infrastructure/fastapi-patterns/SKILL.md) | Patterns for production FastAPI services: app factory, thin routes, separate Pydantic schemas, dependency-injected DB and auth, async I/O, error envelope, security and tests that override dependencies. |  |
| [git-workflow-and-versioning](infrastructure/git-workflow-and-versioning/SKILL.md) | Git discipline for every code change: small atomic commits, short-lived branches, pre-commit checks, worktrees for parallel agents, safe recovery and bisect. |  |
| [browser-testing-with-playwright](testing/browser-testing-with-playwright/SKILL.md) | Verifies browser-rendered behavior with Chrome DevTools MCP: screenshots, DOM, console, network, performance traces and accessibility tree. |  |
| [test-driven-development](testing/test-driven-development/SKILL.md) | Drives code changes with a failing test first and proves bug fixes with a reproduction test; also runs a QA pass on a web app before shipping. | qa |

## Rules for a skill

- One folder per skill with a `SKILL.md`. Claude Code does not load a loose `name.md`.
- Under 6,000 bytes. Say only what a strong model would otherwise skip or get wrong.
- The description says what it does and when to use it. That text is all Claude sees before loading the skill.
- Prefer extending a skill to adding one.

## Install

    for d in $(find . -name SKILL.md -not -path './archive/*' -exec dirname {} \;); do
      ln -sfn "$PWD/${d#./}" ~/.claude/skills/$(basename $d)
    done

## Archive

`archive/` keeps the skills that were merged or retired, unchanged. `pytorch-patterns` and `foundation-models-on-device`
are there because nothing current uses them; link one to use it.

Foundry's worker does not read these. Its skills are in the Foundry repository, `knowledge/foundry-skills`.

## Sources & Attribution

- **addyosmani/agent-skills** (MIT) — 14 skills, verbatim copies. Production-grade engineering patterns.
- **garrytan/gstack** — 3 skills (investigate, pr-review, qa), conceptually extracted and rewritten for standalone use.
- **affaan-m/everything-claude-code** — 7 skills (4 verbatim copies: fastapi-patterns, cost-aware-llm-pipeline, foundation-models-on-device, pytorch-patterns; 3 rewritten: agent-eval, docker-patterns, autonomous-loops, deep-research, design-system).
- **anthropics/skills** — 1 skill (mcp-builder), with added Anti-Rationalizations and Verification sections.
- **multica-ai/andrej-karpathy-skills** — 1 skill synthesized (llm-behavior-guidelines), converted from flat guidelines to 6-section format.

---

## License

Skills are sourced from:
- **addyosmani/agent-skills** — MIT License
- **garrytan/gstack** — License varies (research); concepts extracted under fair use for education/reference
- **affaan-m/everything-claude-code** — License varies (Apache 2.0 primary)
- **anthropics/skills** — Apache 2.0
- **multica-ai/andrej-karpathy-skills** — MIT License

Synthesized and rewritten skills in this repository are released under MIT License. See individual skill files for original source and license.

---

## Quick Start

1. **Install the plugin:**
   ```bash
   # In Claude Code
   /plugin install curated-skills
   ```

2. **Trigger a skill by phrase:**
   ```
   "I need to debug this issue" → invokes investigate
   "Let's write tests first" → invokes test-driven-development
   "Ship this to production" → invokes shipping-and-launch
   ```

3. **Read anti-rationalizations first:**
   Every skill has a "Common Rationalizations" section. This is where the value is—it lists common mistakes and how to avoid them.

---

## Feedback

Found an error? Want to suggest a skill? Open an issue at the original source repositories:
- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills/issues)
- [garrytan/gstack](https://github.com/garrytan/gstack/issues)
- [affaan-m/everything-claude-code](https://github.com/affaan-m/everything-claude-code/issues)
- [anthropics/skills](https://github.com/anthropics/skills/issues)
