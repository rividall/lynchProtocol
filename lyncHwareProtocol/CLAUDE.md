# {{PROJECT_NAME}} -- Claude Code Instructions

## Before ANY Task

Read these docs in order before writing code:

1. **README.md** -- Hardware platform, peripherals, software stack, project structure, doc update checklist
2. **docs/ARCHITECTURE.md** -- Process model, threading, state machine, hardware abstraction, power management. **Read this before making ANY design decision.**
3. **docs/HARDWARE.md** -- Pin assignments, wiring, BOM, interface protocols. **Read this before touching ANY hardware-facing code.**
4. **docs/DECISIONS.md** -- Every decision with its reason and the alternatives. A settled item stays settled until the project owner reopens it.
5. **docs/TODO.md** -- Open decisions, known issues & technical notes. Update when finding completed TODOs.
6. **docs/PROGRESS.md** -- What's built, what's in progress
7. **docs/research/RESEARCH.md** -- Index of all research & analysis docs

For component-specific context, check the relevant docs linked from RESEARCH.md.

## Rules

- **Read official docs first.** Before using any package, library, hardware driver, or tool -- read its official documentation. Not your training data, not your memory. The actual docs. Hardware libraries change pinout conventions, deprecate methods, and introduce breaking changes. Always verify.
- **Follow ARCHITECTURE.md** for all system design decisions -- process boundaries, threading model, state transitions.
- **Follow HARDWARE.md** for all pin assignments and wiring. Never assume a pin is free. Check the doc.
- **New component or library?** Follow the 3-stage pipeline in docs/research/RESEARCH.md: Research -> Analysis doc -> Integration doc.
- **docs/DECISIONS.md is where all decisions live.** A recommendation is a proposal until the project owner agrees to it. Until then it stays in docs/TODO.md as an open decision with numbered options. A settled decision stays settled until the project owner reopens it. An entry marked "Inferred, unconfirmed" is checked with the project owner before work that depends on it.
- **A changed decision keeps its earlier version.** Before rewriting an entry in docs/DECISIONS.md, copy it as it stands to docs/DECISIONS-HISTORY.md, with the dates it was in force and the reason for the change. Then rewrite the entry under the same number.
- **NEVER commit secrets.** No API keys, tokens, WiFi passwords, or credentials in code. Keep them in a config file that is gitignored. If you find a hardcoded secret, flag it as a [Security] TODO immediately.
- **Do NOT run git commands** (commit, push, etc.) unless the user explicitly asks.
- **Hardware safety first.** Never skip validation of sensor readings. Never ignore power thresholds. Never write code that could leave hardware in an unsafe state (motors running, heaters on, batteries overcharging).
- **Embedded constraints matter.** Consider RAM, CPU, storage, and power consumption in every decision. Avoid heavyweight frameworks. Prefer direct hardware access over abstraction layers unless there's a strong reason.

<!--
  Add project-specific rules below. Examples:
  - **All I2C reads must have timeout protection** -- sensors can hang the bus.
  - **GPIO cleanup on exit** -- always register atexit handlers to release pins.
  - **Read-only filesystem in production** -- all writes go to tmpfs or dedicated partitions.
  - **Battery monitoring runs independently** -- never couple it to application logic.
  - **Log to tmpfs** -- SD card writes kill the card. Use /tmp for logs, rotate aggressively.
-->

## After Completing a Feature

Follow the 7-step doc update checklist in README.md:

1. **README.md** -- Hardware Platform, Peripherals, Software Stack, Project Structure, Architecture Notes, Development Progress
2. **PROGRESS.md** -- Check off completed items
3. **TODO.md** -- Update pending TODOs, check off completed ones
4. **DECISIONS.md** -- If a decision was taken or changed
5. **ARCHITECTURE.md** -- If process model, state machine, threading, or system design changed
6. **HARDWARE.md** -- If wiring, peripherals, pin assignments, or BOM changed
7. **docs/research/RESEARCH.md** -- If new analysis docs were created

This is not optional. Do it before considering a feature "done".
