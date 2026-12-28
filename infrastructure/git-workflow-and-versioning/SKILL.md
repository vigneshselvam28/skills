---
name: git-workflow-and-versioning
description: Git discipline for every code change: small atomic commits, short-lived branches, pre-commit checks, worktrees for parallel agents, safe recovery and bisect. Use when committing, branching, splitting a change, resolving conflicts, or running parallel agents.
---

# Git Workflow and Versioning

Commits are save points. Every code change goes through git. The main remote is a self-hosted Gitea; GitHub is a push mirror. Do GitHub work (PRs, issues, API) with `gh`.

## 1. Branching

1. Keep `main` always deployable. Branch from it.
2. Merge feature branches within 1-3 days. Release branches are fine when stabilizing a release.
3. Prefer a feature flag over a long-lived branch for unfinished work.
4. Names: `feature/<desc>`, `fix/<desc>`, `chore/<desc>`, `refactor/<desc>`, kebab-case.
5. Delete branches after merge. Never force-push a shared branch.

## 2. Commit Rules

1. Commit after each working slice: implement, test, verify, commit, next slice. No large uncommitted piles.
2. One logical change per commit. Keep refactors, formatting and behavior changes in separate commits, ideally separate PRs. A rename inside a feature commit is acceptable if the reviewer agrees.
3. Size: about 100 lines is easy to review. About 300 is fine for one logical change. Over about 1000, split it.
4. Message format: `<type>: <short description>`, then an optional body explaining why, not what. Types: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`. Never `update auth.ts` or `misc`.
5. Tests pass before every commit.
6. Build clean history from the start. Do not plan to squash a messy history later.

## 3. Pre-Commit Checks

```bash
git diff --staged                                              # read what is staged
git diff --staged | grep -i "password\|secret\|api_key\|token" # secrets check
npm test && npm run lint && npx tsc --noEmit                   # project checks, JS example
```

For JS projects, automate with lint-staged and husky. Run the project's own test, lint and type commands otherwise.

## 4. Generated and Ignored Files

- Commit lockfiles and migrations the project expects.
- Never commit `node_modules/`, `dist/`, `.next/`, `.env`, `*.pem`, or IDE config (unless the team shares it).
- `.gitignore` must cover `node_modules/`, `dist/`, `.env`, `.env.local`, `*.pem`. Add it before the first commit.

## 5. Parallel Agents: Worktrees

```bash
git worktree add ../project-feature-a feature/task-creation
git worktree remove ../project-feature-a   # after its branch is merged
```

- One agent per worktree. Agents then cannot clobber each other's files.
- A failed experiment costs nothing: remove its worktree.

## 6. Save Points and Recovery

1. Change passes tests: commit and continue.
2. Change fails: stop, revert to the last commit, investigate.
3. `git reset --hard HEAD` discards every uncommitted change. Check `git status` and `git diff` first and confirm nothing in them is needed.

## 7. Finding a Regression

```bash
git bisect start
git bisect bad HEAD
git bisect good <known-good-commit>
# run the test at each checkout git offers, then mark it good or bad
git bisect reset   # ends the bisect and returns to the original branch
```

Also: `git log --oneline -20`, `git blame <file>`, `git log --grep="<word>" --oneline`.

## 8. Change Summary

After any change, report three lists:
- CHANGES MADE: each file and what changed.
- NOT TOUCHED ON PURPOSE: nearby problems left alone because they are out of scope.
- CONCERNS: assumptions the reviewer should confirm, and new dependencies with their cost.

## Red Flags

- Large uncommitted changes accumulating.
- Vague commit messages (`fix`, `update`, `misc`).
- Formatting mixed into behavior changes.
- Committed `node_modules/`, `.env` or build artifacts.
- A branch that has drifted far from main.
- Force-push to a shared branch.

## Verification (every commit)

- [ ] One logical change.
- [ ] Message says why and uses a type.
- [ ] Tests pass.
- [ ] No secrets in `git diff --staged`.
- [ ] No formatting-only changes mixed with behavior.
- [ ] `.gitignore` covers the standard exclusions.
