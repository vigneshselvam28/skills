---
name: api-and-interface-design
description: Rules for designing stable APIs, module boundaries and type contracts that are hard to misuse. Use when adding REST endpoints, changing a public interface, defining a contract between modules or between frontend and backend, or shaping a schema that drives an API. Not for reviewing an existing diff; see code-review-and-quality.
---

# API and Interface Design

Design interfaces so the right use is easy and misuse is hard. This covers REST, GraphQL, module boundaries and component props.

## Rules

1. **Contract first.** Write the types or signatures before the implementation. For each operation, state what it returns, what it throws, whether it is partial (PATCH) or idempotent (DELETE of a missing item succeeds).
2. **Assume Hyrum's Law.** Every observable behavior becomes a dependency once anyone uses it: error text, ordering, timing, undocumented quirks. Expose only what you intend, and do not leak implementation details.
3. **One version at a time.** Extend an interface rather than forking it. Avoid designs that force consumers to pick between two versions of the same thing.
4. **Change additively.** New fields are optional. Never remove a field, change a field's type, or make an optional field required on an existing interface. Removal needs a deprecation path planned at design time.
5. **One error format everywhere.** Body: `{"error": {"code": "VALIDATION_ERROR", "message": "...", "details": optional}}`. Status codes: 400 invalid data; 401 not authenticated; 403 authenticated but not allowed; 404 not found; 409 conflict; 422 failed validation; 500 never exposes internals. Never mix throwing, returning null and returning `{error}` in one API.
6. **Validate only at boundaries.** Validate in route and form handlers, on third-party responses, and when loading environment or config. Do not re-validate between internal functions or on data from your own database.
7. **Treat third-party responses as untrusted.** Check shape and content before any logic, decision or rendering.
8. **Naming.** Plural nouns, no verbs in URLs (`GET /api/tasks`, not `/api/getTasks`). Query params and response fields in camelCase. Booleans start with is, has or can. Enum values UPPER_SNAKE.
9. **Paginate every list endpoint from the start.** Query: `page`, `pageSize`, `sortBy`, `sortOrder`. Response: `data` plus `pagination` with `page`, `pageSize`, `totalItems`, `totalPages`. Filters are query params.
10. **PATCH for partial updates.** Only the provided fields change. Do not use PUT, which forces the full object.
11. **Separate input and output types.** The input type holds what the caller sends. The output type adds server-generated fields such as id, createdAt, updatedAt and createdBy.
12. **Sub-resources for owned children.** `/api/tasks/:id/comments`.
13. **Model variants as discriminated unions** with a `type` tag, so consumers get exhaustive narrowing.
14. **Brand ID types** (TaskId, UserId) so one cannot be passed where the other is expected.
15. **Commit the types or OpenAPI spec with the implementation.** They are the documentation and the test surface.

## Red Flags

- An endpoint that returns different shapes depending on conditions
- Mixed error formats across endpoints
- Validation scattered through internal code instead of at the boundary
- A breaking change to an existing field
- A list endpoint without pagination
- Verbs in REST paths
- Third-party data used without validation

## Finish Checklist

- [ ] Every endpoint has typed input and output schemas
- [ ] One error format across all endpoints
- [ ] Validation happens only at boundaries
- [ ] Lists are paginated
- [ ] New fields are additive and optional
- [ ] Naming is consistent across endpoints
- [ ] Types or spec are committed with the code
