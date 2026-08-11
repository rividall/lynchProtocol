# Lynch Protocol

Personal development framework for structuring, building, and deploying projects. Every new project starts here: pick a variant, run the scaffolder, get a project folder with filled-in docs and (for full-stack apps) a working code scaffold ready for `make dev`.

The protocol solves one problem: without structured docs, AI context compresses and forgets, and so do I. Every decision, every port assignment, every architecture choice lives in markdown files that survive session resets, context windows, and sleep.


## Variants

Four doc-template sets, each tailored to a different kind of project. Every variant includes a README, CLAUDE.md (AI coding instructions), PROGRESS.md, and TODO.md. The fuller variants add API docs, style guides, server infrastructure, and research pipelines.

| Variant | Path | Use when | Docs included |
|---------|------|----------|---------------|
| **lynchLocalDev** | `lynchLocalDev/` | Full-stack apps with backend + frontend + server deployment. Most projects use this. | README, CLAUDE.md, API.md, PROGRESS.md, STYLEGUIDE.md, TODO.md, SERVER-INFRASTRUCTURE.md, research/ |
| **lynchDev** | `lynchDev/` | Backend-only apps, APIs, services. No server infrastructure docs. | README, CLAUDE.md, API.md, PROGRESS.md, STYLEGUIDE.md, TODO.md, research/ |
| **lyncHtmlDev** | `lyncHtmlDev/` | Static HTML/CSS/JS sites, landing pages. No backend, no API docs. | README, CLAUDE.md, PROGRESS.md, STYLEGUIDE.md, TODO.md |
| **lyncHwareProtocol** | `lyncHwareProtocol/` | Hardware projects (Raspberry Pi, ESP32, Arduino). Includes hardware specs, wiring tables, architecture docs. | README, CLAUDE.md, PROGRESS.md, TODO.md, ARCHITECTURE.md, HARDWARE.md, research/ |

All templates use `{{PLACEHOLDER}}` values that the scaffolder fills in during the interview.


## The Scaffolder Skill

`lynch-project-scaffolder.skill` is a Cowork/Claude Code skill that automates project creation. It interviews you about what you want to build, then produces a complete project folder.

### What it does

1. **Interviews you**: app idea, variant, tech stack, deployment details (subdomain, ports), notifications (yes/no, broadcast vs per-user), and feature phasing
2. **Reads templates fresh** from whichever variant you picked
3. **Fills in all placeholders** with real values from the interview
4. **Copies the code scaffold** (if using the default stack with lynchLocalDev or lynchDev): FastAPI + PostgreSQL + React, fully wired with Docker, Alembic migrations, JWT auth helpers, typed API client, Makefile, and optionally Apprise + ntfy notifications
5. **Assigns ports** by reading `SERVER-INFRASTRUCTURE.md` to avoid conflicts, then updates it with the new project's entry
6. **Writes everything** to a ready-to-develop project folder

### Default stack (when the code scaffold is included)

FastAPI (Python) + PostgreSQL 16 + React 18 + TypeScript + Vite. The scaffold includes:

- Backend: FastAPI app with health endpoint, CORS, async SQLAlchemy, Alembic migrations, Pydantic Settings, JWT helpers, bcrypt, file uploads, pytest with async fixtures
- Frontend: React 18 with react-router-dom, Vite, TypeScript, typed fetch wrapper, nginx for production
- Infrastructure: docker-compose.yml (db + backend + frontend), Makefile (`make dev`, `make rebuild`, `make deploy`), .env.example, .gitignore
- Optional: Apprise + ntfy notification service (broadcast and per-user modes), background checker stub with lifespan hook
- Admin panel integration: `ADMIN_API_KEY` config, `/admin/` route surface with `X-Admin-Key` auth, standard DB tables (workspaces, users, user_workspaces)

### Installing the skill

Drop `lynch-project-scaffolder.skill` into your Cowork skills or Claude Code skill directory. The skill bundles the full code scaffold inside it.

### Repackaging after changes

If you edit the scaffold or SKILL.md:

```bash
cd ~/.claude/skills/skill-creator
PYTHONPATH=. python scripts/package_skill.py /path/to/lynch-project-scaffolder/ /path/to/_lynchProtocol/
```


## Server Infrastructure

`SERVER-INFRASTRUCTURE.md` is the single source of truth for all server details: machines, ports, subdomains, Docker containers, Cloudflare Tunnel config, and the port map.

### The pattern

- **Master file**: `_lynchProtocol/SERVER-INFRASTRUCTURE.md` tracks everything across all projects. The scaffolder reads it to check port conflicts and appends new entries when creating a project.
- **Per-project lightweight file**: Each repo gets its own `docs/SERVER-INFRASTRUCTURE.md` containing only that app's ports, subdomain, and container names. This is what Claude Code sees when working inside a repo.

Projects don't reference the master file because VS Code only has access to the repo it's working in. The scaffolder handles port assignment centrally, so there's no reason for a repo to reach outside itself.

### Machines

| Machine | Hostname | Role |
|---------|----------|------|
| Mini PC | `cepelynvault` | Primary server. Hosts all web apps + Minecraft. Debian 13, SSD, 15GB RAM. |
| Raspberry Pi | `mc` | Network monitoring only. Pi-hole + Uptime Kuma. Completely independent. |

### Traffic flow

All public traffic goes through Cloudflare Tunnels. No ports exposed to the internet (except Minecraft 25565). No reverse proxy. No local SSL. Cloudflare terminates TLS at the edge.

```
Browser -> subdomain.buenalynch.com (Cloudflare DNS)
        -> Cloudflare edge (TLS termination)
        -> Tunnel to the correct machine
        -> cloudflared forwards to localhost:<port>
        -> Docker container serves the response
```

### Database containers

All database containers are internal only, no host port exposed. Access through `docker exec`. This lets multiple apps run their own Postgres on the default 5432 internally without conflicts.


## Deployment Guide

`DEPLOY.md` covers the step-by-step process for taking a new app from Docker container to public HTTPS URL:

1. Start the Docker container (`make deploy`)
2. Add CNAME record in Cloudflare DNS
3. Add ingress rule to the tunnel config on the server
4. Restart cloudflared
5. Verify
6. Add Uptime Kuma monitor

Tunnel UUIDs and troubleshooting table are in DEPLOY.md.


## Notifications

`notifications-analysis.md` documents the research behind the Apprise + ntfy notification stack. Covers ntfy (self-hosted notification server), Telegram Bot API, and Apprise (universal adapter). The recommendation: Apprise as the abstraction layer with ntfy as the primary backend.

The scaffolder optionally includes notification plumbing in new projects:

- **Broadcast mode**: single comma-separated `NOTIFICATION_URLS` config, everyone gets the same notification
- **Per-user mode**: `NOTIFICATION_URL_TEMPLATE` with `{user_id}` placeholder, each user gets their own ntfy topic
- **Background checker**: stub that runs on a configurable interval via asyncio in the FastAPI lifespan, ready for custom logic (overdue items, reminders, daily digests)


## Doc Philosophy

Every template enforces one principle: **docs are the only thing that survives.** Context gets compressed. Sessions end. Memory fails. The docs don't.

Key patterns across all variants:

- **CLAUDE.md** tells AI assistants what to read and what rules to follow before writing any code. It's the first file Claude Code reads when opening a project.
- **PROGRESS.md** tracks phased development with concrete checkboxes. Each phase produces something runnable.
- **TODO.md** captures every TODO immediately. No "I'll add it later." Context compression will eat it.
- **research/** follows a 3-stage pipeline: Research (evaluate a package) -> Analysis doc (decision + rationale) -> Deployment doc (setup + troubleshooting). Every third-party library gets at least an analysis doc.
- **7-step doc update checklist** runs after every feature: README, PROGRESS, TODO, API, SERVER-INFRASTRUCTURE, RESEARCH, deployment doc. Not optional.


## Folder Structure

```
_lynchProtocol/
  README.md                        <- you are here
  SERVER-INFRASTRUCTURE.md         <- master port/subdomain/container registry
  DEPLOY.md                        <- step-by-step deployment guide
  notifications-analysis.md        <- Apprise + ntfy research & recommendation
  lynch-project-scaffolder.skill   <- packaged scaffolder skill (includes code scaffold)
  lynchLocalDev/                   <- full-stack variant templates
    README.md
    CLAUDE.md
    docs/
      API.md
      PROGRESS.md
      SERVER-INFRASTRUCTURE.md     <- lightweight template (not the master)
      STYLEGUIDE.md
      TODO.md
      research/
        RESEARCH.md
        RESEARCH_TEMPLATE.md
        HOW_TO_RESEARCH_PACKAGES.md
  lynchDev/                        <- backend-only variant templates
    README.md
    CLAUDE.md
    docs/
      API.md, PROGRESS.md, STYLEGUIDE.md, TODO.md
      research/
        RESEARCH.md, RESEARCH_TEMPLATE.md, HOW_TO_RESEARCH_PACKAGES.md
  lyncHtmlDev/                     <- static site variant templates
    README.md
    CLAUDE.md
    docs/
      PROGRESS.md, STYLEGUIDE.md, TODO.md
  lyncHwareProtocol/               <- hardware variant templates
    README.md
    CLAUDE.md
    docs/
      ARCHITECTURE.md, HARDWARE.md, PROGRESS.md, TODO.md
      research/
        RESEARCH.md
```


## Quick Reference

| I want to... | Do this |
|---------------|---------|
| Start a new project | Run the scaffolder skill in Cowork. Say "new project" and describe what you want. |
| Check which ports are taken | Read `SERVER-INFRASTRUCTURE.md` (this folder). |
| Deploy an app to the server | Follow `DEPLOY.md`. |
| Add a package to a project | Follow the 3-stage research pipeline in that project's `docs/research/RESEARCH.md`. |
| Update the scaffolder | Edit files in the skill folder, then repackage with `package_skill.py`. |
| See active projects and subdomains | `SERVER-INFRASTRUCTURE.md`, "Which subdomains go where" section. |
