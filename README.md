# Lynch Protocol

Personal development framework for structuring, building, and deploying projects. Every new project starts here: pick a variant, run the scaffolder, get a project folder with filled-in docs and (for full-stack apps) a working code scaffold ready for `make dev`. For a project that already exists, the context-engineer skill builds the same doc set around it.

The protocol solves one problem: without structured docs, AI context compresses and forgets, and so do I. Every decision, every architecture choice, every TODO lives in markdown files that survive session resets, context windows, and sleep.


## Variants

Three doc-template sets, each tailored to a different kind of project. Every variant includes a README, CLAUDE.md (AI coding instructions), PROGRESS.md, and TODO.md. The fuller variants add API docs, style guides, and research pipelines.

No variant assumes anything about hosting. Machines, networks and domains differ from person to person, so server details are not part of the templates. If you deploy to your own server, give the scaffolder your own server infrastructure file and it will work from that (see below).

| Variant | Path | Use when | Docs included |
|---------|------|----------|---------------|
| **lynchDev** | `lynchDev/` | Anything with a backend: full-stack apps, APIs, services. Most projects use this. | README, CLAUDE.md, API.md, PROGRESS.md, STYLEGUIDE.md, TODO.md, research/ |
| **lyncHtmlDev** | `lyncHtmlDev/` | Static HTML/CSS/JS sites, landing pages. No backend, no API docs. | README, CLAUDE.md, PROGRESS.md, STYLEGUIDE.md, TODO.md |
| **lyncHwareProtocol** | `lyncHwareProtocol/` | Hardware projects (Raspberry Pi, ESP32, Arduino). Includes hardware specs, wiring tables, architecture docs. | README, CLAUDE.md, PROGRESS.md, TODO.md, ARCHITECTURE.md, HARDWARE.md, research/ |

All templates use `{{PLACEHOLDER}}` values that the scaffolder fills in during the interview.


## The Scaffolder Skill

`lynch-project-scaffolder.skill` is a Cowork/Claude Code skill that automates project creation. It interviews you about what you want to build, then produces a complete project folder.

### What it does

1. **Picks the variant** from your description and asks you to confirm it: hardware or software first, then, for software, an app with a backend (`lynchDev`) or a plain website (`lyncHtmlDev`)
2. **Interviews you**: the idea, tech stack or hardware details, project name, notifications (yes/no, broadcast vs per-user), and feature phasing
3. **Reads templates fresh** from that variant
4. **Fills in the placeholders** with real values from the interview. For hardware it never guesses a pin, address or spec: what isn't known stays a placeholder and goes into TODO.md
5. **Copies the code scaffold** (if using the default stack with lynchDev; `lyncHtmlDev` gets a small nginx static-site scaffold, hardware projects get docs only): FastAPI + PostgreSQL + React, fully wired with Docker, Alembic migrations, JWT auth helpers, typed API client, Makefile, and optionally Apprise + ntfy notifications
6. **Writes everything** to a ready-to-develop project folder

### Deploying to your own server (optional)

The scaffolder has no built-in hosting setup. If you keep a file describing your servers (machines, domain, ports in use, how traffic reaches a container), attach it or point to it when you start, and say you want it used. Any name and layout works. The scaffolder then:

- picks ports that don't conflict with what your file lists, and asks for a subdomain
- adds deployment docs to the project: a lightweight `docs/SERVER-INFRASTRUCTURE.md` with only that app's details, a deployment section in the README, deployment rules in CLAUDE.md, and a deployment phase in PROGRESS.md, all taken from your file
- adds the new project to your file, so the next project isn't offered the same ports

Without a server file, projects use ports 3000 and 8000 on localhost and get no deployment docs. Your server file stays private; it is never part of this repo.

### Default stack (when the code scaffold is included)

FastAPI (Python) + PostgreSQL 16 + React 18 + TypeScript + Vite. The scaffold includes:

- Backend: FastAPI app with health endpoint, CORS, async SQLAlchemy, Alembic migrations, Pydantic Settings, JWT helpers, bcrypt, file uploads, pytest with async fixtures
- Frontend: React 18 with react-router-dom, Vite, TypeScript, typed fetch wrapper, nginx for production
- Infrastructure: docker-compose.yml (db + backend + frontend), Makefile (`make dev`, `make rebuild`, `make deploy`), .env.example, .gitignore
- Optional: Apprise + ntfy notification service (broadcast and per-user modes), background checker stub with lifespan hook
- Admin panel integration: `ADMIN_API_KEY` config, `/admin/` route surface with `X-Admin-Key` auth, standard DB tables (workspaces, users, user_workspaces)


## The Context Engineer Skill

`context-engineer.skill` is the docs-only counterpart to the scaffolder. The scaffolder creates a new project; context-engineer goes into a project that **already exists** and builds the protocol's doc set around it. It never touches code or other non-doc files. A project created with the scaffolder already has its docs and does not need context-engineer run on it.

It works for code projects of any stack and for non-code projects (research, grant proposals, business initiatives, creative work, curricula). It has no server or deployment assumptions, so it suits teams that don't share this repo's infrastructure setup.

### What it does

1. **Asks one question up front**: is this a code project, a non-code project, or a hybrid
2. **Reads the project**: structure, manifests, config, entry points, routes, models, existing docs (or, for non-code, the documents, notes and research materials)
3. **Scans for secrets**: hardcoded keys, credentials in config files, connection strings with inline passwords, and secret files in git history. Every hit is read and triaged before it is recorded, so false alarms like `confirmPassword` stay out of TODO.md. Secret values are never written into a doc.
4. **Writes the docs on best guesses**, with no interview. Anything the project doesn't settle goes on an assumptions list.
5. **Asks you to confirm once, at the end**, with the drafts in front of you: the assumptions list, plus any security findings

### What it produces

| Project type | Docs |
|--------------|------|
| **Code** | README, CLAUDE.md, PROGRESS.md, TODO.md, plus API.md (if there is an API), STYLEGUIDE.md (if there is UI) and research/ |
| **Non-code** | README, CLAUDE.md, PROGRESS.md, TODO.md, DECISIONS.md and research/, plus optional STAKEHOLDERS.md, STYLEGUIDE.md or GLOSSARY.md |

Security findings go first in TODO.md under `[Security]`, rated CRITICAL, HIGH, MEDIUM or LOW.

In non-code projects, decisions the skill deduces from the project files are marked `Inferred — unconfirmed` in DECISIONS.md. The generated CLAUDE.md tells the AI to confirm an inferred decision with you before doing work that depends on it, then mark it `Confirmed`.

### Relationship to this repo

The skill carries its own doc templates. It fetches two reference files from this repo at run time, `lynchDev/docs/research/RESEARCH_TEMPLATE.md` and `HOW_TO_RESEARCH_PACKAGES.md`, and generates equivalents if the fetch fails. Nothing else in the repo is required to use it.


## Doc Philosophy

Every template enforces one principle: **docs are the only thing that survives.** Context gets compressed. Sessions end. Memory fails. The docs don't.

Key patterns across all variants:

- **CLAUDE.md** tells AI assistants what to read and what rules to follow before writing any code. It's the first file Claude Code reads when opening a project.
- **PROGRESS.md** tracks phased development with concrete checkboxes. Each phase produces something runnable.
- **TODO.md** captures every TODO immediately. No "I'll add it later." Context compression will eat it.
- **research/** follows a 3-stage pipeline: Research (evaluate a package) -> Analysis doc (decision + rationale) -> Deployment doc (setup + troubleshooting). Every third-party library gets at least an analysis doc.
- **Doc update checklist** runs after every feature: README, PROGRESS, TODO, API, RESEARCH. Not optional.


## Folder Structure

```
_lynchProtocol/
  README.md                        <- you are here
  lynch-project-scaffolder.skill   <- packaged scaffolder skill (includes code scaffold)
  context-engineer.skill           <- packaged docs-only skill for existing projects
  lynchDev/                        <- backend / full-stack variant templates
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
| Add protocol docs to an existing project | Run the context-engineer skill inside the project folder. Say "context-engineer this". |
| Scaffold a project for my own server | Give the scaffolder your server infrastructure file when you start, and tell it to use it. |
| Add a package to a project | Follow the 3-stage research pipeline in that project's `docs/research/RESEARCH.md`. |
