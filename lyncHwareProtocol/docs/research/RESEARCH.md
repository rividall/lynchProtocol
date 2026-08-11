# Research, Analysis & Integration Docs

This folder contains all technical research, component analysis, and integration documentation for {{PROJECT_NAME}}. It follows a three-stage pipeline for evaluating and integrating new components, libraries, and hardware.

---

## The Pipeline

Every new component, library, or major hardware change goes through three stages:

1. **Research** -- Evaluate the component or library. For hardware: check datasheets, pinouts, voltage levels, driver availability, power draw. For software: check compatibility, dependencies, maintenance status. Use the research template if a formal writeup is warranted.
2. **Analysis** -- Document the decision: why this component/library, how it fits the project, pros/cons, alternatives considered. Named `{component}-analysis.md`.
3. **Integration** -- Track how it was integrated: wiring, configuration, code changes, known issues, troubleshooting. Named `{component}-integration.md`.

Not every component needs all three stages. A simple resistor swap doesn't need an analysis doc. But any new IC, sensor, actuator, or third-party library **must** have at least an analysis doc explaining why it was chosen.

### Hardware-Specific Considerations

When evaluating hardware components, always check:

- **Voltage compatibility** -- Does it run at 3.3V or 5V? Does your board's GPIO tolerate the voltage? Do you need a level shifter?
- **Interface** -- I2C, SPI, UART, GPIO, USB? Is the bus already in use? Are there address conflicts?
- **Power draw** -- How much current does it need? Can your power supply handle it? Does it affect battery life?
- **Driver availability** -- Is there a maintained Python/C library? Does it work on your OS and board?
- **Physical fit** -- Will it fit in the enclosure? Are the mounting holes compatible?

---

## Documents in This Folder

### Analysis Docs
| File | Component | Recommendation |
|------|-----------|----------------|

<!--
  Add rows as you create analysis docs. Format:
  | [component-analysis.md](./component-analysis.md) | What it is | ✅ YES / ❌ NO / ⚠️ CONDITIONAL |
-->

### Integration Docs
| File | Component | Status |
|------|-----------|--------|

<!--
  Add rows as you create integration docs. Format:
  | [component-integration.md](./component-integration.md) | Brief description | Integrated YYYY-MM-DD / In progress |
-->

---

## Adding New Docs

- **New component?** Evaluate it, write `{component}-analysis.md` with rationale
- **Integrating a component?** Create `{component}-integration.md` with wiring, config, code, and troubleshooting
- **Update RESEARCH.md** when adding new docs -- keep the tables current

---

## Quick Links

- [Project README](../../README.md) -- Hardware platform, peripherals, software stack
- [ARCHITECTURE.md](../ARCHITECTURE.md) -- System design, process model, state machine
- [HARDWARE.md](../HARDWARE.md) -- Pin assignments, wiring, BOM
- [PROGRESS.md](../PROGRESS.md) -- What's built, what's next
- [TODO.md](../TODO.md) -- Pending tasks

---

**Last Updated:** {{DATE}}
