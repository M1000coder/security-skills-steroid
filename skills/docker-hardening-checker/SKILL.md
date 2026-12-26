---
name: docker-hardening-checker
description: "Reviews Dockerfiles and compose files for root users, bloated images and exposed ports. Use before shipping a container image to production or a public registry."
---

# Docker Hardening Checker

Shrink attack surface and image size without breaking the application.

## Inputs to gather first
- Dockerfile and docker-compose files
- Application runtime requirements and listening ports
- Base image policy and whether multi-stage builds are allowed

If a required input is missing, ask one focused question; do not invent facts, numbers, sources or user data.

## Procedure
1. Check base image pinning, digest use and whether the tag is end-of-life
2. Flag running as root and add a non-root user with correct file ownership
3. Convert to multi-stage build so compilers and secrets stay out of the final image
4. Audit copied files for .env, .git and credentials leaking into layers
5. Review compose settings: privileged mode, host network, mounted docker socket, exposed ports
6. Add healthcheck, read-only filesystem where possible, and dropped Linux capabilities

## Output format
Hardened Dockerfile and compose file with a diff summary and remaining risks.

End with a short "Next step" line naming the single most useful follow-up action.

## Guardrails
- Never bake secrets into build args or layers; use BuildKit secret mounts
- Do not suggest privileged mode or docker socket mounts as a fix
- Verify the app still starts as non-root before calling the image hardened
- State uncertainty plainly and separate verified facts from assumptions.
- Never expose secrets, personal data or credentials found in inputs; redact them in outputs.

## Example request
> Harden a Node API image that runs as root, copies the whole repo, and exposes the debug port.
