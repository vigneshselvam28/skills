---
name: shipping-and-launch
description: Sets up CI quality gates and runs production launches for non-Foundry projects, with feature flags, staged rollout thresholds, rollback plans and post-launch checks. Use when setting up CI, deploying to production, or planning a rollout. Not for Foundry, which deploys through its Ivaldi service.
---

# Shipping and Launch

Foundry's own services deploy through its Ivaldi service with an owner passkey. Never deploy them by hand. This skill is for other projects.

Every launch must be reversible, observable and incremental.

## 1. CI Quality Gates

Run these in order on every PR and push to main. Stop at the first failure.

1. Lint (eslint, prettier)
2. Type check (`npx tsc --noEmit`)
3. Unit tests
4. Build, with no warnings
5. Integration tests against a throwaway database
6. E2E (Playwright/Cypress), optional
7. Dependency audit (`npm audit --audit-level=high` for Node)
8. Bundle size check

Rules:
- Never disable a gate. Lint fails: fix the lint. Test fails: fix the code.
- CI never holds production secrets. Store CI credentials in GitHub Secrets, even for test databases.
- Failed CI: paste the exact failure output to the agent and ask for a fix verified locally before the next push.
- Pipeline over 10 minutes: cache dependencies, run lint/typecheck/test/build as parallel jobs, path-filter, shard tests, move slow tests to a schedule, then larger runners.
- Branch protection: at least 1 approval, required status checks, no force-push to main.
- Dependabot or Renovate weekly, at most 5 open PRs. Name a build cop to fix or revert a broken build.

## 2. Pre-Launch Checklist

Do not launch until every item is true:
- Tests, build, lint and type check pass on the release commit.
- No secrets in code or git history. No `console.log` debug output in production code.
- Input validation and auth checks on every user-facing endpoint.
- CORS lists specific origins, not `*`. Security headers set (CSP, HSTS). Auth endpoints rate limited.
- Environment variables set in production. Migrations applied or ready, with the rollback command written down.
- Health endpoint returns 200. Error reporting and logs configured. DNS, SSL and CDN set up.
- Accessible: keyboard works, contrast 4.5:1 for text, zero axe-core or Lighthouse warnings.
- Performance: Core Web Vitals in "Good", no N+1 queries on critical paths, indexes for hot queries, bundle within budget.
- README, API docs and changelog updated.

## 3. Feature Flags

Deploy with the flag off. Release separately.

1. Deploy with flag OFF. Verify health and error monitoring.
2. Enable for the team. Watch 24 hours.
3. Canary at 5%. Watch 24-48 hours against baseline.
4. Raise to 25%, 50%, 100%. Same monitoring each step. Be ready to drop back a step.
5. Full rollout. Watch 1 week. Then remove the flag and dead code path.

Rules:
- Every flag has an owner and an expiry date. Remove it within 2 weeks of full rollout.
- Do not nest flags. Test both states in CI.
- A flag is also the fastest kill switch: disable it instead of redeploying.

## 4. Staged Rollout Thresholds

Compare each stage to the pre-release baseline.

| Metric | Advance | Hold and investigate | Roll back |
|---|---|---|---|
| Error rate | within 10% | 10-100% above | more than 2x |
| P95 latency | within 20% | 20-50% above | more than 50% above |
| Client JS errors | no new error types | new errors at under 0.1% of sessions | new errors at over 0.1% |
| Business metric | neutral or up | down under 5% (may be noise) | down over 5% |

Roll back immediately on: error rate over 2x, P95 over 50% worse, user reports spiking, data integrity problems, or a security vulnerability.

Production deploy from main: after the deploy, watch errors for 15 minutes. Errors appear: roll back.

## 5. Rollback Plan (write before deploying)

Record in the release notes:
- Trigger conditions, using the thresholds above.
- Steps, fastest first: disable the flag (under 1 minute), redeploy the previous version (under 5 minutes), or `git revert <commit>` and push.
- Database rollback if a migration has one (under 15 minutes), e.g. `npx prisma migrate rollback`. State whether data the feature wrote is kept or cleaned up.
- Who to tell when rolling back.

Test the rollback path, or confirm it works, before the launch.

## 6. Post-Launch Verification

First hour, in order:
1. Health endpoint returns 200.
2. Error dashboard shows no new error types.
3. Latency shows no regression.
4. Run the critical user flow by hand.
5. Logs flow and are readable.
6. Rollback mechanism confirmed.

## 7. Monitoring

- Server: error rate (total and per endpoint), p50/p95/p99 latency, request volume, DB pool, disk, queue depth.
- Client: LCP, INP, CLS, JS errors.
- Error boundary and server error handler both report to the tracking service. The server returns a generic 500.

## Red Flags

- Deploying with no rollback plan or no production monitoring.
- Big-bang release, flags with no owner, or nobody watching the first hour.
- Production config set by memory, not code.

## Finish Check

Before deploy: checklist complete, flag configured, rollback written, dashboards live, team told.
After deploy: health 200, error and latency normal, critical flow works, logs flowing, rollback verified.
