# {{PROJECT_NAME}} -- Claude Code Instructions

## Before ANY Task

Read these docs in order before writing code:

1. **README.md** -- Tech stack, project structure, architecture, doc update checklist
2. **docs/TODO.md** -- Known issues & technical notes 
3. **docs/PROGRESS.md** -- What's built, what's in progress
4. **docs/research/RESEARCH.md** -- Index of all research, analysis & deployment docs

For feature-specific context, check the relevant docs linked from RESEARCH.md.

## Rules

- **Read official docs first.** Before using any package, library, or tool -- read its official documentation. Not your training data, not your memory. The actual docs.
- **docs/TODO.md is where all todos live.** Update all TODOS and keep theme here to work on them after finishing a main task.
- **NEVER commit secrets.** No API keys, tokens, passwords, or credentials in code. Use environment variables and .env files (which are gitignored). If you find a hardcoded secret, flag it as a [Security] TODO immediately.
- **Follow STYLEGUIDE.md** for all UI changes -- colors, typography, component patterns.
- **Follow API.md conventions** for all endpoint changes.
- **New package?** Follow the 3-stage pipeline in docs/research/RESEARCH.md: Research -> Analysis doc -> Deployment doc.
- **Do NOT run ANY git commands unless explicitly asked**

<!--
  Add project-specific rules below. Examples:
  - **When giving a docker command always add sudo** for docker build, docker compose, etc.
  - **Always use strict TypeScript** -- no `any` types.
  - **All new endpoints must have tests** before merging.
-->

## After Completing a Feature

Follow the 5-step doc update checklist in README.md:

1. **README.md** -- Tech Stack, Project Structure, Architecture Notes, Development Progress
2. **PROGRESS.md** -- Check off completed items
3. **TODO.md** -- when finding TODOs already completed
4. **API.md** -- If endpoints were added, changed, or removed
5. **docs/research/RESEARCH.md** -- If new analysis or deployment docs were created

This is not optional. Do it before considering a feature "done".
