# Container Standards

| | |
| --- | --- |
| **Status** | Draft |
| **Version** | 0.1 |
| **Source** | `docs/standards/containers.md` |
| **Owner** | OLG DevOps team |
| **Applies to** | Dockerfiles and Compose files |
| **Last reviewed** | 2026-12-04 |
| **Related** | [general.md](./general.md), [security.md](./security.md), [ci-cd.md](./ci-cd.md) |

## Purpose

Small, reproducible, least-privilege container images. Compose files are for local development and supporting stacks such as monitoring.

## Dockerfile

- **Pin the base image** to a specific version, ideally with a digest: `python:3.12.x-slim@sha256:...`. Match the runtime version the code is tested on.
- **Run as a non-root user.** Add a `USER` with a fixed numeric UID after installing dependencies.
- **Add a `HEALTHCHECK`**, or rely on the load balancer health check and say so in a comment, so an unhealthy container is replaced.
- **Order layers for the cache:** system packages, then the dependency manifest and install, then application code.
- Use `--no-install-recommends`, clean the package lists in the same `RUN`, and use `pip install --no-cache-dir` (or the equivalent for other package managers).
- **Keep the image small and clean.** Use a multi-stage build when build tools aren't needed at runtime. Keep `.git`, `.env`, tests, and virtual environments out through `.dockerignore`.
- **Never `COPY` a secret or pass one with `ARG`.** Anything in a layer can be recovered. Use build secrets or runtime injection.
- Use the exec form for `CMD` and `ENTRYPOINT` when no shell logic is needed. If you use `sh -c`, for example to run migrations first, say why in a comment.
- Version images per release, and make them immutable, so rollback is a redeploy.
- Lint with `hadolint` and scan images for vulnerabilities in CI **[automated]**.

## Compose

- 2-space YAML, pinned image tags, and quoted port mappings (`"8000:8000"`).
- Take secrets from an `.env` file that isn't committed. Never inline them.
- Use named volumes for state.
- Add a `healthcheck` to every service another service depends on, and use `depends_on` with `condition: service_healthy`.
- Bind published ports to `127.0.0.1` for local-only services.
- Don't use a Compose file as a production deployment description unless the repository decision says so.

## Revision history

| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 0.1 | 2026-12-04 | Benjie Velarde | Initial draft |
