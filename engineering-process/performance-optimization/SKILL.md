---
name: performance-optimization
description: Finds and fixes measured performance bottlenecks in web front ends and backend services. Use when a spec sets a latency or load budget, users report slowness, Core Web Vitals fail, or a change may have regressed speed. Not for speculative tuning without evidence.
---

# Performance Optimization

## Rule

Measure before changing anything. Every optimization needs a baseline number, a fix aimed at the measured bottleneck, and a second measurement showing the gain. Do not add complexity for work you did not measure.

## Workflow

1. **Measure.** Record a baseline with real numbers.
2. **Identify.** Name the bottleneck the measurement shows. Do not assume it.
3. **Fix** that one bottleneck.
4. **Verify.** Measure again and compare with the baseline.
5. **Guard.** Add a budget check, monitoring, or a test that fails on regression.

## Choosing What to Measure

Use the symptom:

- Slow first load: check bundle size and code splitting; check TTFB in the network waterfall (DNS and TCP/TLS delays, then server time); check render-blocking CSS and JS.
- Sluggish interaction: profile the main thread for tasks over 50ms, form re-render cost, and layout thrash or forced reflows.
- Slow page after navigation: measure API response times and look for request waterfalls and N+1 fetches.
- Single slow endpoint: profile its queries and check indexes. All endpoints slow: check connection pool, memory and CPU. Intermittent: check lock contention, GC pauses and external dependencies.

Two measurement types, both needed:

- Synthetic (Lighthouse, DevTools Performance trace): controlled, repeatable; use it in CI and to isolate causes.
- Real-user (web-vitals library, CrUX): proves a fix helped real users. Required before claiming user-facing improvement.

Backend: log response time per endpoint, time suspect queries, and use APM if available.

## Core Web Vitals Thresholds

- LCP: good at or under 2.5s; poor over 4.0s.
- INP: good at or under 200ms; poor over 500ms.
- CLS: good at or under 0.1; poor over 0.25.

## Common Fixes

- **N+1 queries:** load related rows in one query (eager load or join). One query per parent row is the bug.
- **Unbounded lists:** paginate with a limit and an explicit order. No endpoint returns a whole table.
- **Images:** set width and height on every image to prevent layout shift. The LCP image gets high fetch priority and is not lazy. Below-the-fold images get `loading="lazy"` and `decoding="async"`. Use responsive sources (srcset and sizes) and modern formats with fallbacks.
- **Re-renders (React):** pass stable object references (hoist constant options); memoize only components or computations that profiling shows are expensive. Overusing memo is also a fault.
- **Bundle size:** split heavy, rarely used features and routes with lazy loading and Suspense. Do not rewrite import styles to chase tree-shaking. Modern bundlers already tree-shake ESM packages marked `sideEffects: false`.
- **Caching:** cache rarely changing reads with a TTL. Set `Cache-Control` on API responses that can be stale. Static assets with content-hashed filenames get long max-age and `immutable`.

## Budgets

Set and enforce in CI:

- JavaScript (initial): under 200KB gzipped.
- CSS: under 50KB gzipped.
- Each above-the-fold image: under 200KB.
- Fonts: under 100KB total.
- API p95: under 200ms.
- Time to Interactive on 4G: under 3.5s.
- Lighthouse Performance: 90 or higher.

CI checks: `npx bundlesize --config bundlesize.config.json` and `npx lhci autorun`. Detailed checklists live in `references/performance-checklist.md` if it exists in this skill folder.

## Red Flags

- Optimizing without profiling data.
- N+1 patterns in new data fetching.
- List endpoints with no pagination.
- Images without dimensions, lazy loading or responsive sizes.
- Bundle size rising across PRs with no review.
- No production performance monitoring.

## Finish Checks

- Before and after numbers, both recorded.
- The named bottleneck is the one that changed.
- Core Web Vitals in the "good" range for the affected pages, where measured.
- Bundle size did not grow significantly.
- No new N+1 queries; new list endpoints are paginated.
- Budget checks pass in CI, if configured.
- Existing tests pass: the optimization did not change behavior.
