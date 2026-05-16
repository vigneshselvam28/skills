---
name: docker-patterns
description: Build efficient, reproducible, multi-architecture Docker images. Use when containerizing applications, building for both x86 and ARM (Pi), or optimizing image size and layer caching.
---

# Docker Patterns

## Overview

Docker images should be: reproducible (same inputs = same output), small (fast to pull), and portable (run everywhere). Multi-stage builds, layer caching strategy, and security hardening are the patterns that make this happen.

## When to Use

- Containerizing a new service
- Building for multiple architectures (Mac Mini linux/amd64 + Raspberry Pi linux/arm64)
- Optimizing image size or build time
- Securing a Dockerfile against vulnerabilities

## When NOT to Use

- For local development (use docker-compose instead, rebuilds are frequent)
- For CI/CD test runners (use the host runner; Docker adds overhead for CI)

## Multi-Stage Dockerfile Pattern

```dockerfile
# Stage 1: Builder (large, has build tools)
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Runtime (minimal, only app code)
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/package*.json ./
RUN npm ci --production
USER node
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

**Why:** Builder stage has 500MB of dev dependencies. Runtime stage has only 50MB (prod deps + app code). Final image is 50MB, not 500MB.

## Layer Caching Strategy

**Principle:** large, infrequently-changing layers go early; small, frequently-changing layers go last.

```dockerfile
# Good: deps first (change rarely), code last (change often)
FROM node:20-alpine
COPY package*.json ./
RUN npm ci                 # Layer A: stable, cached between builds
COPY . .                   # Layer B: rebuilds when code changes
RUN npm run build

# Bad: code first (change often), deps last
FROM node:20-alpine
COPY . .                   # Layer A: rebuilds often, invalidates cache
RUN npm ci                 # Layer B: rebuilds with Layer A even if unchanged
RUN npm run build
```

## Multi-Architecture Builds (buildx)

For Athena: build for both linux/amd64 (Mac Mini) and linux/arm64 (Raspberry Pi).

```bash
# Enable buildx (Docker buildkit)
docker buildx create --name builder --driver-opt network=host
docker buildx use builder

# Build multi-arch image and push to registry
docker buildx build --platform linux/amd64,linux/arm64 \
  -t registry.example.com/myapp:latest \
  --push .

# Or build locally (single arch), useful for testing
docker buildx build --platform linux/arm64 -t myapp:arm64 .
```

## Security Hardening

```dockerfile
FROM node:20-alpine

# Use non-root user (not root)
RUN addgroup -g 1001 nodejs && \
    adduser -S nodejs -u 1001

# Don't install unnecessary packages (Alpine is already minimal)
# Avoid: alpine + apk add *; each package = potential vulnerability

# Copy files with correct permissions (not as root)
COPY --chown=nodejs:nodejs . .

# Switch to non-root user before CMD
USER nodejs

# No secrets in Dockerfile
# Secret handling: use Docker secrets, environment variables, or mounted volumes
```

## Common Rationalizations

| Rationalization | Why It's Wrong | Correct Behavior |
|---|---|---|
| "Just use one big stage" | No layer caching, slow builds, large images | Multi-stage; separate builder from runtime |
| "Use the latest tag" | Breaks reproducibility (image changes without warning) | Pin base image version (node:20.10.0, not node:latest) |
| "Run as root, fix it later" | Security debt, exploits get full container access | Run as non-root from day one |
| "Don't need buildx, just build locally" | Builds for wrong architecture (arm64 build runs on amd64 host) | Use buildx for cross-compile |

## Red Flags

- **Large layers** (each > 100MB)
  - Sign: Dockerfile has unnecessary tools, copied cache, build artifacts
  - Fix: multi-stage builder, clean up in same RUN command

- **Secret artifacts in layers** (API keys, passwords in COPY)
  - Sign: docker history shows secrets
  - Fix: use Docker secrets or build-time args, exclude from final image

- **Base image bloat** (FROM ubuntu instead of alpine)
  - Sign: image 400MB+
  - Fix: use alpine or distroless base

- **Single-arch builds** (only linux/amd64 available)
  - Sign: image fails on Raspberry Pi
  - Fix: use buildx with --platform linux/amd64,linux/arm64

## Verification

Before shipping a Docker image:
- [ ] Multi-stage build: builder and runtime are separate
- [ ] Layer audit: no layer > 100MB
- [ ] Security scan: docker scan or trivy shows no critical vulns
- [ ] Builds for both linux/amd64 and linux/arm64
- [ ] Tests run in final image (confirms it actually works)
- [ ] No secrets in docker history
