# Lynch Protocol

Software development framework for structuring, building, and deploying projects. Every new project starts here: pick a variant, run the scaffolder, get a project folder with filled-in docs and (for full-stack apps) a working code scaffold. For a project that already exists, the context-engineer skill builds the same doc set around it.

The protocol solves one BIG problem: without structured docs, AI context compresses and forgets, and so will you. Every decision, every architecture choice, every TODO lives in markdown files that survive session resets, context windows, and sleep.

If this saves you time, a star helps others find it. Problems or ideas: open an issue.

## Quick start

You need Claude with custom skills: the Claude desktop app (Cowork), claude.ai, or Claude Code. You don't need to clone this repo. The skills fetch the templates from it when they run.

**1. Download the skill file you need (or both)**

| You want to... | Download |
|----------------|----------|
| Start a new project (web app, plain website or hardware) | [lynch-project-scaffolder.skill](https://github.com/rividall/lynchProtocol/releases/latest/download/lynch-project-scaffolder.skill) |
| Add the docs to a project that already exists | [context-engineer.skill](https://github.com/rividall/lynchProtocol/releases/latest/download/context-engineer.skill) |

These links always fetch the latest release. Earlier versions and the notes for each one are on the [Releases page](https://github.com/rividall/lynchProtocol/releases).

**2. Install it** (the steps are the same for either skill)

- **Claude desktop app or claude.ai:** go to Customize > Skills, click "+", choose "Create skill", then "Upload a skill", and pick the file. A `.skill` file is a ZIP archive, so if the upload only accepts `.zip`, rename it. Menu names change over time: [Anthropic's guide to skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude) has the current steps.
- **Claude Code:** unzip it into your skills folder. Use `~/.claude/skills/` for all your projects, or `.claude/skills/` inside one project. Run the line for the skill you downloaded, or both:

  ```bash
  unzip lynch-project-scaffolder.skill -d ~/.claude/skills/
  unzip context-engineer.skill -d ~/.claude/skills/
  ```

**3. Run it**

- **New project:** open a session in the folder where the project should be created and say "new project", then describe what you want to build. The scaffolder picks a variant, asks you to confirm it, interviews you and writes the project folder.
- **Existing project:** open a session in the project's folder and say "context-engineer this". It reads the project, writes the docs, and asks you to confirm its assumptions at the end.

After that, any AI session that opens the project reads `CLAUDE.md` first and knows what to read and which rules to follow.

## Variants

Three doc-template sets, each tailored to a different kind of project. Every variant includes a README, CLAUDE.md (AI coding instructions), PROGRESS.md, and TODO.md. The fuller variants add API docs, style guides, and research pipelines.

No variant assumes anything about hosting. Machines, networks and domains differ from person to person, so server details are not part of the templates. If you deploy to your own server, give the scaffolder your own server infrastructure file and it will work from that (see below).

| Variant | Path | Use when | Docs included |
|---------|------|----------|---------------|
| **lynchDev** | `lynchDev/` | Anything with a backend: full-stack apps, APIs, services. Most projects use this. | README, CLAUDE.md, DECISIONS.md, API.md, PROGRESS.md, STYLEGUIDE.md, TODO.md, research/ |
| **lyncHtmlDev** | `lyncHtmlDev/` | Static HTML/CSS/JS sites, landing pages. No backend, no API docs. | README, CLAUDE.md, PROGRESS.md, STYLEGUIDE.md, TODO.md |
| **lyncHwareProtocol** | `lyncHwareProtocol/` | Hardware projects (Raspberry Pi, ESP32, Arduino). Includes hardware specs, wiring tables, architecture docs. | README, CLAUDE.md, DECISIONS.md, PROGRESS.md, TODO.md, ARCHITECTURE.md, HARDWARE.md, research/ |

All templates use `{{PLACEHOLDER}}` values that the scaffolder fills in during the interview.


## The Scaffolder Skill

`lynch-project-scaffolder.skill` is a Cowork/Claude Code skill that automates project creation. It interviews you about what you want to build, then produces a complete project folder.

### What it does

1. **Picks the variant** from your description and asks you to confirm it: hardware or software first, then, for software, an app with a backend (`lynchDev`) or a plain website (`lyncHtmlDev`)
2. **Interviews you**: the idea, tech stack or hardware details, project name, notifications (yes/no, broadcast vs per-user), and feature phasing
3. **Reads templates fresh** from that variant
4. **Fills in the placeholders** with real values from the interview. For hardware it never guesses a pin, address or spec: what isn't known stays a placeholder and goes into TODO.md
5. **Records your decisions** (lynchDev and hardware): each thing you chose in the interview becomes an entry in DECISIONS.md with your reason and the options that lost. Questions left open go to TODO.md as open decisions. Plain websites get no DECISIONS.md
6. **Copies the code scaffold** (if using the default stack with lynchDev; `lyncHtmlDev` gets a small nginx static-site scaffold, hardware projects get docs only): FastAPI + PostgreSQL + React, fully wired with Docker, Alembic migrations, JWT auth helpers, typed API client, Makefile, and optionally Apprise + ntfy notifications
7. **Writes everything** to a ready-to-develop project folder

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
| **Code** | README, CLAUDE.md, PROGRESS.md, TODO.md, DECISIONS.md (not for static sites), plus API.md (if there is an API), STYLEGUIDE.md (if there is UI) and research/ |
| **Non-code** | README, CLAUDE.md, PROGRESS.md, TODO.md, DECISIONS.md and research/, plus optional STAKEHOLDERS.md, STYLEGUIDE.md or GLOSSARY.md |

Security findings go first in TODO.md under `[Security]`, rated CRITICAL, HIGH, MEDIUM or LOW.

In an existing project most decisions have to be deduced from the files, so each entry in DECISIONS.md is one of two kinds. A decision the project's documents state outright, or that you confirm, is a normal entry. One the skill only deduced is marked `Inferred, unconfirmed`, and the generated CLAUDE.md tells the AI to check it with you before doing work that depends on it. Open questions go to TODO.md as open decisions.

### Relationship to this repo

The skill carries its own doc templates. It fetches two reference files from this repo at run time, `lynchDev/docs/research/RESEARCH_TEMPLATE.md` and `HOW_TO_RESEARCH_PACKAGES.md`, and generates equivalents if the fetch fails. Nothing else in the repo is required to use it.


## Doc Philosophy

Every template enforces one principle: **docs are the only thing that survives.** Context gets compressed. Sessions end. Memory fails. The docs don't.

Key patterns across all variants:

- **CLAUDE.md** tells AI assistants what to read and what rules to follow before writing any code. It's the first file Claude Code reads when opening a project.
- **PROGRESS.md** tracks phased development with concrete checkboxes. Each phase produces something runnable.
- **TODO.md** captures every TODO immediately. No "I'll add it later." Context compression will eat it. It also holds the open decisions: questions waiting for an answer, each with numbered options.
- **DECISIONS.md** records what was decided, why, and which options lost. It covers product, logic, design and process decisions as well as technical ones, so several people and several AI sessions work from the same answers. Entries are numbered (D-01, D-02) and the other docs cite the numbers. A proposal becomes a decision only when the project owner agrees to it. When a decision changes, its earlier version is kept in DECISIONS-HISTORY.md with the reason for the change. Used in lynchDev and hardware projects, and left out of plain websites.
- **research/** follows a 3-stage pipeline: Research (evaluate a package) -> Analysis doc (decision + rationale) -> Deployment doc (setup + troubleshooting). Every third-party library gets at least an analysis doc.
- **Doc update checklist** runs after every feature: README, PROGRESS, TODO, DECISIONS, API, RESEARCH. Not optional.


## Folder Structure

```
_lynchProtocol/
  README.md                        <- you are here
  LICENSE                          <- MIT
  lynch-project-scaffolder.skill   <- packaged scaffolder skill (includes code scaffold)
  context-engineer.skill           <- packaged docs-only skill for existing projects
  lynchDev/                        <- backend / full-stack variant templates
    README.md
    CLAUDE.md
    docs/
      DECISIONS.md, API.md, PROGRESS.md, STYLEGUIDE.md, TODO.md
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
      ARCHITECTURE.md, HARDWARE.md, DECISIONS.md, PROGRESS.md, TODO.md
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


## License

[MIT](LICENSE). You can use, change and share the templates and the skills, including in commercial work, as long as the copyright notice stays with them. The projects you create with them are yours.


If this saved you time, a star helps others find it. Problems or ideas: open an issue.