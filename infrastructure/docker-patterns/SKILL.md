---
name: docker-patterns
description: Builds small, reproducible Docker images with multi-stage builds, layer caching, non-root users, and linux/arm64 builds for the Raspberry Pi 4B. Use when writing or changing a Dockerfile or building images for Pi deploys. Not for local dev loops or CI test runners.
---

# Docker Patterns

Images run on a Raspberry Pi 4B, which is arm64. Every image must build for `linux/arm64`. A plain `docker build` produces the host architecture, so a Mac build will not run on the Pi unless you use buildx with `--platform`.

Not for local development (use docker-compose) or CI test runners (use the host runner).

## 1. Dockerfile Rules

1. Multi-stage. The builder holds build tools and dev dependencies. The runtime stage holds only the built app and production dependencies.
2. Order layers by change rate: copy dependency manifests and install first, copy source last.
3. Pin the base image to a version (`node:20.10.0-alpine`), never `latest` or an unpinned tag.
4. Run as non-root. Create the user and group with fixed IDs, use `COPY --chown`, and set `USER` before `CMD`.
5. Never `COPY` or `ARG` a secret into a layer. `docker history` shows it. Inject secrets at runtime through env vars, Docker secrets or mounted files.
6. Clean caches in the same `RUN` that creates them.
7. Use Alpine or distroless. Install only the packages the app needs.

Node example:

```dockerfile
FROM node:20.10.0-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20.10.0-alpine
WORKDIR /app
RUN addgroup -g 1001 nodejs && adduser -S nodejs -u 1001
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist
COPY --from=builder --chown=nodejs:nodejs /app/package*.json ./
RUN npm ci --production
USER nodejs
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

## 2. Building for the Pi

```bash
docker buildx create --name builder --driver-opt network=host
docker buildx use builder

# Local single-arch test build, arm64 for the Pi
docker buildx build --platform linux/arm64 -t myapp:arm64 .

# Push a multi-arch image (add amd64 only if the project needs it)
docker buildx build --platform linux/arm64,linux/amd64 -t <registry>/myapp:<tag> --push .
```

Test the arm64 image on the Pi or under arm64 emulation before calling it shipped. Do not rely on the amd64 image.

## 3. Red Flags and Fixes

- Layer over 100 MB: the builder's leftovers leaked into the runtime stage. Split stages and clean in the same `RUN`.
- Secret visible in `docker history`: remove it, rotate the secret, rebuild without it.
- Image over 400 MB: base image is too heavy. Switch to Alpine or distroless.
- Image fails on the Pi with an exec format error: it was built for amd64 only. Rebuild with `--platform linux/arm64`.
- Container runs as root: add a non-root user.
- `FROM ...:latest`: pin the version.

## 4. Verification

- [ ] Builder and runtime stages are separate.
- [ ] No layer over 100 MB (check with `docker history <image>`).
- [ ] `trivy image <image>` (or `docker scan`) shows no critical vulnerabilities.
- [ ] Image builds for `linux/arm64`.
- [ ] Tests run inside the final image and pass.
- [ ] No secrets in `docker history`.
- [ ] Process runs as the non-root user.
- [ ] Base image pinned to a version.
