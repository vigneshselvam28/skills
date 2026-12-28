---
name: security-and-hardening
description: Rules for writing security-sensitive code that handles untrusted input, authentication, sessions, secrets, storage, uploads or third-party calls. Use when building or changing those parts of an app. Not for reviewing a diff; the built-in /security-review command does that.
---

# Security and Hardening

Treat every external input as hostile, every secret as sacred, and every authorization check as mandatory. Stack: Rust, Python/FastAPI and web front ends, developed on a Mac and hosted on a Raspberry Pi. Secrets come from the macOS Keychain on the Mac and Docker secrets on the Pi. Never put them in code, committed config or logs.

## Always

1. Validate all external input at the boundary: route and form handlers, CLI args, config loading, and third-party responses. Internal functions that share validated types do not re-validate.
2. Parameterize every database query. Never build SQL by concatenation or f-string.
3. Encode output. Rely on framework auto-escaping; do not bypass it.
4. Use HTTPS for all external communication.
5. Hash passwords with bcrypt, scrypt or argon2. For bcrypt use at least 12 salt rounds. Never store plaintext.
6. Set CSP, HSTS, X-Frame-Options and X-Content-Type-Options headers.
7. Session cookies: httpOnly, secure, sameSite (lax at minimum). Load the session secret from the environment.
8. Check authorization on every endpoint: the caller is authenticated, and owns the resource or holds the required role. Authentication alone is not enough.
9. Validate request bodies against a schema at the route. Reject bad input with 422 and a structured error.
10. Rate-limit auth endpoints. Starting numbers from the existing standard: 10 attempts per 15 minutes on auth routes; 100 requests per 15 minutes on the general API.
11. Run a dependency audit (`npm audit` or the ecosystem equivalent) before every release.

## Ask First (needs human approval)

- New or changed authentication flows
- Storing a new category of sensitive data (PII, payment)
- New external service integrations
- CORS changes
- New file upload handlers
- Rate-limit or throttling changes
- Granting elevated permissions or roles

## Never

- Commit secrets (keys, passwords, tokens). Hardcode none.
- Log passwords, tokens, full card numbers or other sensitive data.
- Treat client-side validation as a security boundary.
- Disable security headers for convenience.
- Use `eval()`, or `innerHTML` with user data. If HTML must be rendered, sanitize it first (for example DOMPurify) and never skip that step.
- Store auth tokens in localStorage or any client-readable storage.
- Expose stack traces, SQL errors or internal details. Return a generic message with a structured code.
- Return password hashes, reset tokens or other sensitive fields. Strip them before responding.
- Put user input in an LLM system prompt. Keep it in the user message.
- Let a missing secret fall back silently. Fail at startup with a clear message naming the missing setting.

## Specific Rules

- **Uploads:** allow-list MIME types; cap size (5 MB was the example cap); do not trust the extension; check magic bytes when the type matters.
- **CORS:** allow only known origins from configuration. Never `*`.
- **Data exposure:** whitelist response fields. Encrypt PII at rest where applicable.
- **Password reset tokens:** must expire.
- **Login:** rate-limited.
- **Third-party responses:** untrusted. Validate shape and content before use in logic or rendering.

## Secrets Handling

1. Commit `.env.example` with placeholder values only.
2. Keep `.env`, `.env.local` and `.env.*.local` out of git. Also ignore `*.pem` and `*.key`.
3. Before every commit, check the staged diff: `git diff --cached | grep -i "password\|secret\|api_key\|token"`.
4. If a secret reaches a diff or history: stop, rotate it, then remove it from history.
5. Docs and messages name the secret store item (for example the Keychain item name). They never print the value.

## Triaging Audit Findings

- **Critical or high, reachable in this app:** fix now (update, patch or replace).
- **Critical or high, not reachable** (dev-only, unused path): fix soon, not a blocker.
- **No fix available:** find a workaround, replace the dependency, or allow-list it with a review date.
- **Moderate, reachable in production:** next release. **Moderate, dev-only:** backlog.
- **Low:** regular dependency updates.

Ask: is the vulnerable function actually called; is the dependency runtime or dev-only; can it be exploited in this deployment. When you defer, record the reason and a review date.

## Finish Checklist

- [ ] Audit shows no unresolved critical or high findings that are reachable
- [ ] No secrets in source, config committed, or git history
- [ ] Every external input validated at its boundary
- [ ] Authentication and ownership or role checks on every protected endpoint
- [ ] Passwords hashed; cookies and security headers set as required
- [ ] Auth endpoints rate-limited
- [ ] Error responses leak no internals
- [ ] Sensitive fields absent from responses and logs
