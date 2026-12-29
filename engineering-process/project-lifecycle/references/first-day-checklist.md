# First-day checklist, detail

Use with `../SKILL.md` section 4. Each item says what "done" looks like.

## Repository
- Create on Gitea (`origin`). Add the GitHub push mirror and delete any dead mirror first.
- Visibility: private. Public only after an owner decision, with a LICENSE.
- Default branch `main`. Protect it on Gitea so a failing CI run blocks merge.
- Tag the first release `v0.1.0` once the first deploy works.

## Files
- README: purpose, "Why a separate project", quick start, test command, deploy, rollback, backup and restore, shared
  platform pieces with their failure effect, owner and contact role (not a personal address).
- AGENTS.md: rules for agents (what they may change, what needs owner approval, how to run tests).
- CHANGELOG.md: newest first; one line per user-visible change; dated.
- `.gitignore`: `.env`, `secrets/`, `data/`, local databases, `.venv/`, `node_modules/`, `target/`, `*.pdf` when the project
  handles personal documents.
- `env.example`: every variable the code reads, with a comment and a placeholder value. Never a real value.

## CI
- Use the golden-path template for Foundry-hosted projects, or copy its `ci.yml` pattern for others.
- Steps: full-history secret scan, install, lint, test, dependency audit, build, image build.
- Pin the workflow to a commit SHA, not a branch.
- A zero-test run fails. Check the reported count is above zero.

## Container and compose
- Base images pinned by digest. Record the tag next to the digest in a comment.
- Non-root `USER`. Read-only root filesystem where possible, with `tmpfs` for `/tmp`.
- `cap_drop: [ALL]` and `security_opt: [no-new-privileges:true]` unless a capability is listed and justified.
- Own network: `networks: {<project>_net: {driver: bridge}}`. Do not attach to another project's network.
- Health check in the Dockerfile or compose (`/health/live`, `/health/ready`).
- `restart: unless-stopped`. Memory limit set.
- Publish ports on `127.0.0.1` only.
- Secrets as files (`secrets:` in compose), mounted at `/run/secrets/`.

## Data and backup
- Each stateful volume named in the README, with the command that backs it up.
- Nightly `pg_dump` or file copy, encrypted before it leaves the Pi, copied to the Mac. A restore is tested once and the
  date recorded.

## Monitoring
- Add the health endpoint to `uptime-kuma/setup.py` (HTTP monitor), and a push monitor if the service has no port.
- Monitor names follow `<Project> <role>`.

## Port
- Pick the next free port. Record it in the README and in the Kuma list.
