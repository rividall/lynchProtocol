# {{PROJECT_NAME}} -- Claude Code Instructions

## Before ANY Task

Read these docs in order before writing code:

1. **README.md** -- Tech stack, project structure, architecture, doc update checklist
2. **docs/SERVER-INFRASTRUCTURE.md** -- This app's ports, subdomain, container names. **Read this before making ANY deployment, networking, or Docker decision.**
3. **docs/TODO.md** -- Known issues & technical notes 
4. **docs/PROGRESS.md** -- What's built, what's in progress
5. **docs/research/RESEARCH.md** -- Index of all research, analysis & deployment docs

For feature-specific context, check the relevant docs linked from RESEARCH.md.

## Rules

- **Read official docs first.** Before using any package, library, or tool -- read its official documentation. Not your training data, not your memory. The actual docs.
- **docs/TODO.md is where all todos live.** Update all TODOS and keep theme here to work on them after finishing a main task.
- **Follow STYLEGUIDE.md** for all UI changes -- colors, typography, component patterns.
- **Follow API.md conventions** for all endpoint changes.
- **New package?** Follow the 3-stage pipeline in docs/research/RESEARCH.md: Research -> Analysis doc -> Deployment doc.
- **Do NOT run ANY git commands unless explicitly asked**

### Server & Deployment Rules

- **Use Makefile targets** for all container operations. `make dev` for local development, `make rebuild` after backend changes, `make deploy` on the server. Run `make help` to see all targets. Do not use raw `docker compose` commands unless the Makefile doesn't cover the use case.
- **No reverse proxy in containers.** Cloudflare Tunnel handles all ingress. Do NOT add nginx/Caddy/Traefik in front of services. See SERVER-INFRASTRUCTURE.md for the traffic flow.
- **No SSL certificates.** Cloudflare terminates TLS at the edge. Do NOT install certbot, Let's Encrypt, or generate local certs.
- **No exposed ports to the internet.** All web traffic goes through Cloudflare Tunnels. The only exception is Minecraft (port 25565). New services get a subdomain + tunnel ingress rule, never a port forward.
- **New subdomain = 3 steps.** (1) Add CNAME in Cloudflare DNS pointing to tunnel UUID, (2) Add ingress rule in `/etc/cloudflared/config.yml`, (3) Restart cloudflared. Document the chosen port in SERVER-INFRASTRUCTURE.md.
- **Pick a port that doesn't conflict.** Before assigning a port to a new service, check docs/SERVER-INFRASTRUCTURE.md for ports already in use.
- **Docker Compose per project.** Each project gets its own `docker-compose.yml` in its repo root. Shared infrastructure (tunnels, Pi-hole, Uptime Kuma) is documented but not managed by project compose files.

<!--
  Add project-specific rules below. Examples:
  - **Always use strict TypeScript** -- no `any` types.
  - **All new endpoints must have tests** before merging.
  - **Image uploads** must validate file type and size on both frontend and backend.
  - **Mobile-first** -- all UI must be designed for small screens first.
-->

## After Completing a Feature

Follow the 7-step doc update checklist in README.md:

1. **README.md** -- Tech Stack, Project Structure, Architecture Notes, Development Progress
2. **PROGRESS.md** -- Check off completed items
3. **TODO.md** -- When finding TODOs already completed
4. **API.md** -- If endpoints were added, changed, or removed
5. **SERVER-INFRASTRUCTURE.md** -- If ports, subdomains, containers, or tunnel config changed
6. **docs/research/RESEARCH.md** -- If new analysis or deployment docs were created
7. **Relevant deployment doc** in docs/research/ -- Update status, known issues

This is not optional. Do it before considering a feature "done".
