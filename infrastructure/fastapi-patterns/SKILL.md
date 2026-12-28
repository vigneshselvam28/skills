---
name: fastapi-patterns
description: Patterns for production FastAPI services: app factory, thin routes, separate Pydantic schemas, dependency-injected DB and auth, async I/O, error envelope, security and tests that override dependencies. Use when building or reviewing a FastAPI app. Not for non-Python services.
---

# FastAPI Patterns

Routes are a thin HTTP layer over dependencies and services. Keep business logic and persistence out of route handlers.

## 1. Layout

```text
main.py          app factory, middleware, exception handlers, routers
config.py        settings
dependencies.py  DB session, auth user, pagination
exceptions.py    ApiError and handler registration
api/routes/      one router per resource
core/security.py token and password helpers
db/session.py    engine and session factory
schemas/         Pydantic request and response models
services/ or crud/  business and persistence code
tests/
```

## 2. Rules

1. Build the app in `create_app()`. Tests call it for their own instance. Module-level `app = create_app()` only at the bottom of `main.py`.
2. Never combine `allow_origins=["*"]` with `allow_credentials=True`. Browsers reject it. Set origins per environment from config.
3. Split models: `XCreate`, `XUpdate` (every field optional), `XResponse` (`from_attributes=True`). Set `response_model` on every route.
4. Responses never include password hashes, access or refresh tokens, or authorization internals. Do not return ORM objects with those fields.
5. Every request body is a Pydantic model.
6. Sessions, HTTP clients and credentials come from dependencies. Never create them inside a route.
7. `get_db` commits after the handler finishes and rolls back if it raises. Do not commit inside routes.
8. Async routes use async I/O only: `AsyncSession` for the DB, `httpx.AsyncClient` for HTTP. Never call `requests` in an async route.
9. Errors: raise `ApiError(status_code, code, message)`. One handler returns `{"error": {"code": ..., "message": ...}}` so the response shape stays stable.
10. A 500 returns a generic message. Log the exception server-side. Never send internals to the client.
11. Customize OpenAPI by assigning `app.openapi = custom_openapi`. Calling the function once does nothing.
12. Every list endpoint takes `limit` (default 50, max 100) and `offset`, validated with `Query(ge=..., le=...)`.

Minimal dependency:

```python
async def get_db() -> AsyncIterator[AsyncSession]:
    async with session_factory() as session:
        try:
            yield session
            await session.commit()
        except Exception:
            await session.rollback()
            raise
```

## 3. Tests

Override the exact dependency that `Depends` uses:

```python
app.dependency_overrides[get_db] = override_get_db
async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
    ...
app.dependency_overrides.clear()
```

Overriding an internal helper that no route references does nothing. Never let tests open production resources.

## 4. Security

- Hash passwords with `argon2-cffi` or `bcrypt`, or a current passlib-compatible hasher.
- JWT: validate issuer, audience, expiry and signing algorithm. Pin the algorithm; do not accept whatever the token header says.
- Rate limit auth endpoints and write-heavy endpoints.
- Build SQL only with ORM parameter binding or SQLAlchemy Core expressions. Never f-strings.
- Redact tokens, `Authorization` headers, cookies and passwords from logs.
- Run dependency audit tooling in CI.

## 5. Performance

- Configure DB connection pooling explicitly.
- Check for N+1 queries. Eager load on purpose, not by default.
- Add compression only after measuring payload size and CPU cost.
- Cache stable expensive reads, with explicit invalidation.

## 6. Finish Check

- [ ] Every route has a `response_model` and typed Pydantic input.
- [ ] No session, client or credential created inside a route.
- [ ] No wildcard CORS origin with credentials.
- [ ] Auth and write endpoints rate limited.
- [ ] Every list endpoint paginated with a max limit.
- [ ] Tests override `get_db` and pass.
- [ ] No secret, token or password in logs or responses.
