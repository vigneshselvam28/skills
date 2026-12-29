---
name: project-lifecycle
description: Decides whether work needs a new project, names it, and sets up, deploys, maintains and retires a standalone project on the owner's Mac and Pi (repository, CI, compose deploy, backups, monitoring, upkeep). Use when creating a repository or service, when unsure whether work belongs in a new project or an existing one, or when auditing a project against the house standard. Not for feature code inside an existing project (use spec-driven-development), not for CI or launch steps alone (use shipping-and-launch), and not for Foundry's own services, which deploy through Ivaldi.
---

# Project Lifecycle

A project is standalone: it starts, runs, deploys by hand and recovers without any other project. The detailed
checklists are in `references/`.

## 1. New project, or part of one?

Create a new project only when the work has its own user, data, deploy target or change rhythm. Otherwise add a
module to the existing repository.

- Search first: the vault (`zettels/`), `~/Developer/Projects/`, `Skills/README.md`, and `ver/projects/`.
- Write one line in the README: "Why a separate project". If you cannot write it, do not create the project.

## 2. Naming

The mythic name says what the thing does (its job). Pick the tradition by the main language:

| Language | Tradition | Example |
|---|---|---|
| Shell | Aztec | (none yet) |
| Rust | Norse | Foundry crates (Odin, Idunn) |
| Python | Greek | Hades |
| Specs | Tamil or Sanskrit | ver |
| JS/TS | Japanese | Amaterasu, Susanoo |
| C, C++, C# | Egyptian | - |

Existing exceptions (Crucible, Skills, aram, mlxcel) predate this rule. Do not rename without the owner's approval.

## 3. Independence

- A project must start, run, deploy by hand and recover with no other project running.
- Use another project only through a versioned, documented API contract, with a timeout and a working fallback (template: `references/contract-template.md`).
- No shared database, Docker network, imported code, or container with another project. Copy the data instead.
- Shared platform pieces (Docker, DNS, Gitea, the Pi's disk, Tailscale, Cloudflare) are listed in the README with what
  happens when each one fails.

## 4. First-day checklist

Full detail in `references/first-day-checklist.md`. Every item is required unless marked optional.

1. Repository on Gitea (`origin`) with a GitHub push mirror. Private by default.
2. README: purpose, "Why a separate project", run, test, deploy, rollback, shared platform pieces.
3. Agent rules file (AGENTS.md; CLAUDE.md only as a pointer to it).
4. LICENSE (decide and write it, or state the project is private and unlicensed).
5. CHANGELOG.md, with the first entry dated and versioned. Tag each release.
6. `.gitignore` (secrets, data, `.env`, local DBs, venvs). `env.example` with every variable and no values.
7. Tests runnable with one command, with a count check so zero tests fails the run.
8. CI from the golden-path template or the `ci.yml` pattern: secret scan, lint, test, dependency audit, build.
9. Secrets outside code: Docker secret files on the Pi, Keychain on the Mac. Never in the repository or an image.
10. Pinned versions: lockfiles committed; images pinned by digest.
11. Own compose project: own network, own database (if any), health check, `restart: unless-stopped`, non-root user,
    read-only root filesystem where possible, memory limit.
12. Backup of every stateful volume, with a restore test. Stored off the Pi.
13. Uptime Kuma monitor, added to `uptime-kuma/setup.py`.
14. Next free port: check which ports the Pi already binds (`ss -ltn` on the Pi, and Kuma's list) before choosing. Bind to `127.0.0.1`; expose through Tailscale only.

## 5. Upkeep

- Weekly, small: rebuild images, audit dependencies, merge patch updates.
- Monthly window: base images, runtimes, and anything that restarts a host, with a way back. Major versions need approval.
- Each shared platform piece has one owner, a patch rhythm and a stated effect of failure.
- After every deploy: check the health endpoint and the Kuma monitor. Keep the previous image digest for rollback.

## 6. Retirement

1. Owner approves by name the project and the action.
2. Take a final backup. Confirm it restores.
3. Stop the compose project. Remove the Kuma monitor and the port entry.
4. Archive the repository (read-only on Gitea) and keep the git history. Delete volumes only after step 2.
5. Record the retirement in the README and the vault.

## 7. Definition of done, per stage

- **Decided:** the "Why a separate project" line exists and the owner has seen the name.
- **Scaffolded:** the first-day checklist is complete, and the test command passes with a non-zero test count.
- **Built:** CI is green on the Gitea origin, and the contract for each outside call is written down.
- **Deployed:** the health check passes on the Pi, the Kuma monitor is green, and a rollback to the previous digest was
  rehearsed.
- **Operating:** a backup restored in the last 30 days, and the last upkeep entry is in the CHANGELOG.
- **Retired:** section 6 is complete.

## Related skills

- `docker-patterns`: image build rules for the Pi (arm64, non-root, digest pins).
- `shipping-and-launch`: CI gates, rollout and rollback for non-Foundry projects.
- `security-and-hardening`: secrets, auth, untrusted input.
- `documentation-and-adrs`: README, CHANGELOG and ADR rules.
- `git-workflow-and-versioning`: commits, branches and tags.
- `spec-driven-development`: scope of a new project before coding.

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "It's small, it can share the database for now." | A shared database is how one project's outage becomes two. Copy the data. |
| "I'll add the backup later." | Later is when the volume is lost. Add it on day one. |
| "The tag is fine, the digest is overkill." | A tag moves. The deploy must name the exact image that was tested. |
