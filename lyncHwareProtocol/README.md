# {{PROJECT_NAME}}

{{ONE_LINE_DESCRIPTION}}

## Hardware Platform

| Component       | Specification                                           |
| --------------- | ------------------------------------------------------- |
| Board           | {{BOARD_NAME}} (e.g. Raspberry Pi Zero W, ESP32-S3)     |
| OS              | {{OS_NAME_VERSION}} (e.g. Raspbian Lite Bookworm)       |
| CPU / MCU       | {{CPU_SPEC}}                                            |
| RAM             | {{RAM_SPEC}}                                            |
| Storage         | {{STORAGE_SPEC}} (e.g. 32GB microSD, 4MB flash)        |
| Power           | {{POWER_SOURCE}} (e.g. LiPo 2000mAh, USB 5V)          |
| Connectivity    | {{CONNECTIVITY}} (e.g. WiFi, BLE, Ethernet, LoRa)      |

<!--
  Add rows as the platform evolves. Examples:
  | Audio           | USB audio interface (16kHz, 16-bit PCM)                 |
  | Display         | SSD1306 OLED 128x64 via I2C                             |
  | Enclosure       | 3D-printed PLA, 120x80x40mm                             |
-->

## Peripherals & Wiring

| Peripheral          | Interface | Pins / Address        | Driver / Library          |
| ------------------- | --------- | --------------------- | ------------------------- |
| {{PERIPHERAL_1}}    | {{BUS}}   | {{PINS_OR_ADDR}}      | {{DRIVER}}                |
| {{PERIPHERAL_2}}    | {{BUS}}   | {{PINS_OR_ADDR}}      | {{DRIVER}}                |

<!--
  Document every piece of hardware connected to the board. Examples:

  | PN532 NFC reader    | I2C       | SDA=GPIO2, SCL=GPIO3, addr 0x24 | adafruit-circuitpython-pn532 |
  | INA219 power sensor | I2C       | addr 0x43                        | pi-ina219                    |
  | Mute button         | GPIO      | GPIO17 (pull-up, active-low)     | RPi.GPIO / gpiod             |
  | LED matrix          | Serial    | /dev/ttyUSB0 @ 115200            | pyserial                     |
  | Speaker + Mic       | USB Audio | hw:1,0                           | pyalsaaudio (ALSA)           |

  Include pull-up/pull-down configuration, baud rates, I2C addresses, SPI chip selects.
  This table is the single source of truth for wiring. If it's not here, it doesn't exist.
-->

## Software Stack

| Layer           | Technology                                              |
| --------------- | ------------------------------------------------------- |
| Language        | {{LANGUAGE}} (e.g. Python 3.11, C/C++, MicroPython)    |
| Framework       | {{FRAMEWORK}} (e.g. asyncio, Arduino, PlatformIO)       |
| Services        | {{SERVICES}} (e.g. systemd units, cron jobs)            |
| Remote API      | {{REMOTE_API}} (e.g. Supabase, MQTT broker, none)       |
| OTA Updates     | {{OTA_METHOD}} (e.g. GitHub releases, none)             |

<!--
  Add rows as needed. Examples:
  | Audio           | ALSA + pyalsaaudio                                      |
  | VAD             | webrtcvad (mode 3)                                      |
  | NFC             | adafruit-circuitpython-pn532 over I2C                   |
  | Telemetry       | HTTP POST to Supabase (batched, 90s interval)           |
-->

## Project Structure

```
{{PROJECT_ROOT}}/
├── src/
│   ├── main.py              # Application entry point
│   ├── ...
├── config/
│   ├── ...                  # systemd units, config files
├── docs/
│   ├── ARCHITECTURE.md      # System architecture, process model, threading
│   ├── HARDWARE.md          # Pin assignments, wiring diagrams, BOM
│   ├── DECISIONS.md         # Every decision with its reason and the alternatives
│   ├── TODO.md              # Future features & pending tasks
│   ├── PROGRESS.md          # Implementation progress checklist
│   └── research/            # Component research & analysis
└── ...
```

<!--
  Keep this tree updated as the project grows. This is the map.
  Hardware projects tend to have flatter structures than webapps.
  Include config files, systemd units, scripts, and any firmware folders.
-->

## Architecture Notes

<!--
  Document the system design decisions that matter. For hardware projects, this typically covers:

  - **Process model**: Which processes run, their lifecycle, supervision (systemd restart policy)
  - **Threading model**: Which threads exist, what they touch, synchronization strategy
  - **State machine**: System states and transitions (idle, running, error, shutdown)
  - **Hardware abstraction**: How software talks to hardware (direct register, library, HAL)
  - **Power management**: Battery monitoring, shutdown triggers, sleep modes
  - **Boot sequence**: What happens from power-on to ready state
  - **Fail-safe behavior**: What happens when things go wrong (sensor failure, network loss, low battery)

  For complex architectures, break this out into a separate docs/ARCHITECTURE.md file.
  See the Orb project's ARCHITECTURE.md for an example of a thorough hardware architecture doc.
-->

## Development Progress

See [docs/PROGRESS.md](docs/PROGRESS.md) for the full implementation checklist.

**Current status**:
- {{PHASE_STATUS_SUMMARY}}

<!--
  Example:
  - Phase 1 complete -- Hardware bring-up, sensor reads, serial display
  - Phase 2 in progress -- Audio pipeline, WebSocket integration
  - Deployment phase -- systemd services, OTA, read-only filesystem
-->

## Documentation

All documentation starts on this README and lives in .md files for robustness. Your memory WILL fail, and AI WILL compress and forget certain stuff. That is why every step from research, architecture, structure, wiring, configuration, and deployment must absolutely live in the DOCS.

Before coding, read this and all documents. New component or library? Check docs/research/. New feature? Update PROGRESS.md and flag any open items to the user. Hardware change? Update HARDWARE.md and the Peripherals table above. Architecture change? Update ARCHITECTURE.md.

- [ARCHITECTURE.md](docs/ARCHITECTURE.md) -- System design: process model, threading, state machine, hardware abstraction, power management, boot sequence
- [HARDWARE.md](docs/HARDWARE.md) -- Bill of materials, pin assignments, wiring diagrams, interface protocols, hardware configuration
- [DECISIONS.md](docs/DECISIONS.md) -- Every decision with its reason and the alternatives that lost: the board and parts, power, behavior, process. Open decisions wait in TODO.md until the project owner picks.
- [PROGRESS.md](docs/PROGRESS.md) -- What's built, what's next. Go-to place to track all features developed and in development.
- [TODO.md](docs/TODO.md) -- Future features and pending tasks. All TODOs must be added here always, no questions asked. We do not trust AI context. It gets shrunk at weird intervals, and we don't trust it retains all TODOs. So just document it there.
- [Package Research Guide](docs/research/RESEARCH.md) -- Index of all research, analysis & deployment docs. Explains the 3-stage pipeline (research -> analysis -> deployment) and how to evaluate components and libraries.

### After completing a feature, update docs in this order:

1. **README.md** -- Hardware Platform table, Peripherals table, Software Stack, Project Structure, Architecture Notes, Development Progress
2. **[PROGRESS.md](docs/PROGRESS.md)** -- Check off completed items, add new sub-items if needed
3. **[TODO.md](docs/TODO.md)** -- Update pending TODOs, check off completed ones
4. **[DECISIONS.md](docs/DECISIONS.md)** -- If a decision was taken or changed. A changed decision keeps its earlier version in DECISIONS-HISTORY.md
5. **[ARCHITECTURE.md](docs/ARCHITECTURE.md)** -- If process model, state machine, threading, or system design changed
6. **[HARDWARE.md](docs/HARDWARE.md)** -- If wiring, peripherals, pin assignments, or BOM changed
7. **[docs/research/RESEARCH.md](docs/research/RESEARCH.md)** -- If new analysis docs were created, update the tables

This is not optional. Context gets compressed, memory gets lost, sessions end. The docs are the only thing that survives. Update them before you consider a feature "done".

PS: Remember the mantra: "Every piece of code created must conform to the documentation and libraries we are using. Creating code without first looking at the libraries doc pages on their repos is super risky, and leads to spaghettification of code. Unacceptable and totally avoidable. Always read the docs!"
