# {{PROJECT_NAME}} -- System Architecture

**Version:** v0.1.0
**Last Updated:** {{DATE}}

---

## Architecture Philosophy

<!--
  Document the core design principles that guide every decision. Hardware projects need to be explicit about these because embedded constraints force real tradeoffs.

  Examples from a battery-powered IoT device:

  ### 1. Separation of Concerns
  Independent processes with minimal coupling:
  - Battery monitoring runs independently of the application (safety-critical)
  - Configuration/OTA is ephemeral (runs at boot, hands off to main process)
  - Main application handles user-facing logic only

  ### 2. Defensive Programming
  Assumptions about the physical world:
  - Network can fail at any time
  - Hardware sensors can return invalid data or hang the bus
  - Audio devices may become unavailable
  - Power can drop unexpectedly

  ### 3. Embedded Constraints
  Document the hard limits of your platform:
  - CPU: [speed, cores]
  - RAM: [amount, management strategy]
  - Storage: [type, write cycle concerns]
  - Power: [source, efficiency requirements]

  ### 4. Fail-Safe Behavior
  What happens when things go wrong:
  - Sensor failure -> [behavior]
  - Network loss -> [behavior]
  - Low battery -> [behavior]
  - Process crash -> [restart policy]
-->

---

## System Layers

<!--
  Draw the system as stacked layers from application down to hardware. Example:

  ```
  ┌─────────────────────────────────────────────────────────────┐
  │                    Application Layer                         │
  │  - main.py (application logic)                              │
  └─────────────────────────────────────────────────────────────┘
                              ↓
  ┌─────────────────────────────────────────────────────────────┐
  │                  Hardware Abstraction Layer                  │
  │  - sensor drivers, display drivers, GPIO wrappers           │
  └─────────────────────────────────────────────────────────────┘
                              ↓
  ┌─────────────────────────────────────────────────────────────┐
  │                      Kernel / OS Layer                       │
  │  - I2C, SPI, UART, GPIO, ALSA, USB                          │
  └─────────────────────────────────────────────────────────────┘
                              ↓
  ┌─────────────────────────────────────────────────────────────┐
  │                     Physical Hardware                        │
  │  - SoC, sensors, actuators, power supply                    │
  └─────────────────────────────────────────────────────────────┘
  ```
-->

---

## Process Model

<!--
  Document which processes run on the device, how they start, and their lifecycle.

  ### Boot Sequence
  What happens from power-on to "ready" state? Draw it as a flow:
  - Kernel boot -> systemd -> your services start
  - Which services depend on which? (network, hardware init)
  - What order matters?

  ### Process Lifecycle
  For each process:
  - What does it do?
  - Is it persistent or ephemeral?
  - What's the restart policy? (systemd Restart=always/on-failure)
  - What resources does it own? (which hardware, which files)
  - What happens if it crashes?

  ### Process Independence
  Which processes MUST be independent? (e.g., battery monitor must survive app crash)
-->

---

## Threading Model

<!--
  If your application uses threads, document them here.

  For each thread:
  - What does it do?
  - What hardware does it touch?
  - What shared state does it access?
  - What synchronization mechanism protects that state?

  ### Thread Safety Analysis
  | Resource | Access Pattern | Synchronization |
  |----------|---------------|-----------------|
  | sensor_data | Thread A: W, Main: R | threading.Lock |
  | ...      | ...           | ...             |
-->

---

## State Machine

<!--
  Most hardware projects have a state machine. Document:
  - All states (idle, running, error, shutdown, calibrating, etc.)
  - All transitions (what triggers them)
  - What is active in each state (which hardware, which threads)

  Draw it:
  ```
  [BOOT] -> [IDLE] -> [RUNNING] -> [IDLE]
                  \-> [ERROR] -> [IDLE]
                  \-> [SHUTDOWN]
  ```
-->

---

## Power Management

<!--
  Critical for battery-powered devices. Document:
  - Power source and capacity
  - Voltage thresholds (warning, critical, shutdown)
  - Shutdown procedure (graceful vs emergency)
  - Sleep modes (if applicable)
  - Power consumption estimates per state
  - Battery monitoring approach (sensor, polling interval)
-->

---

## Communication Protocols

<!--
  Document all external communication:
  - WiFi/BLE/LoRa: connection management, reconnection logic
  - API calls: endpoints, authentication, retry strategy
  - MQTT/WebSocket: topics, message format, keepalive
  - Local: serial protocols, I2C message format
-->

---

## Filesystem Strategy

<!--
  Especially important for SD card / flash-based storage:
  - Read-only root filesystem? (extends SD card life)
  - tmpfs for volatile data?
  - Where do logs go?
  - Where does persistent config live?
  - Write cycle concerns?
-->

---

## Error Handling & Recovery

<!--
  Hardware projects need explicit error handling strategies:
  - Sensor read failure -> retry? fallback value? shutdown?
  - Bus hang (I2C, SPI) -> timeout? bus reset?
  - Network loss -> queue data? continue offline?
  - Process crash -> systemd restart? watchdog?
  - Filesystem corruption -> fallback config? factory reset?
-->

---

## Design Decisions

<!--
  Log important architectural decisions and their rationale.
  Format:
  ### Decision: [What was decided]
  **Context:** [What prompted the decision]
  **Options considered:** [What alternatives existed]
  **Chosen:** [What was picked and why]
  **Tradeoff:** [What was given up]
-->

---

## Known Limitations

<!--
  Be honest about what the system cannot do or does poorly.
  - Hardware limits (CPU too slow for X, not enough RAM for Y)
  - Software limits (library doesn't support Z, race condition in edge case)
  - Design limits (single-threaded bottleneck, no redundancy)
-->

---

## Future Enhancements

<!--
  Ideas that are too big for TODO.md but worth documenting.
  - Watchdog timer for automatic recovery
  - OTA update mechanism
  - Power optimization (sleep modes, peripheral power gating)
  - Hardware revision changes
-->
