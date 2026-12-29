# API contract between two projects

Use when project A must call project B. Keep it in A's `docs/contracts/` and version it.

```markdown
# Contract: <A> -> <B> <endpoint or event>

- Version: 1.0.0 (semver; a breaking change bumps the major and keeps the old version for one release)
- Owner of B: <owner role>
- Endpoint or message: <method path, or topic and schema>
- Request and response schema: <link to a JSON Schema file in B's repository>
- Auth: <how A authenticates; token name, where it is kept (never in the contract)>
- Timeout: <ms>; retries: <n>, with back-off
- Fallback when B is down: <what A does; must work with no reply>
- Failure effect on A: <what the user sees>
- Tested by: <A's test that calls a stub of B>; <B's test that checks the schema>
```

Rules:
- A may not read B's database, files or containers.
- A keeps working with the fallback when B is stopped. Test this by stopping B.
- Removing a field is a breaking change.
