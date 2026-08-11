# Implementation Progress

Multi-phase build plan for {{PROJECT_NAME}}. Each phase produces a testable increment. ALL DEVELOPMENT MUST CONFORM WITH THE RELATED LIBRARIES AND HARDWARE SPECS. ALWAYS SEARCH FOR THE PROPER DOCUMENTATION OF LIBRARIES AND READ THEM TO MAKE SURE THE CODE CONFORMS TO WHAT THE LIBRARIES EXPECT.

---

## Phase 1: {{PHASE_1_NAME}} **{{STATUS}}**

<!--
  STATUS options: NOT STARTED / IN PROGRESS / COMPLETE
  Phase 1 for hardware projects is typically "hardware bring-up":
  confirm every peripheral works individually before integrating.
-->

### Hardware
- [ ] {{Task description}}
- [ ] {{Task description}}

### Software
- [ ] {{Task description}}
- [ ] {{Task description}}

---

## Phase 2: {{PHASE_2_NAME}} **{{STATUS}}**

### Hardware
- [ ] {{Task description}}

### Software
- [ ] {{Task description}}

---

<!--
  Add more phases as needed. Keep the pattern:

  ## Phase N: Name **STATUS**
  ### Hardware
  - [ ] / [x] Task description
  ### Software
  - [ ] / [x] Task description

  Hardware project phases often follow this pattern:
  1. Hardware bring-up (test each peripheral individually)
  2. Core application logic (integrate peripherals, build main loop)
  3. Reliability & edge cases (error handling, watchdogs, recovery)
  4. Deployment (systemd services, OTA, read-only filesystem, enclosure)

  Tips:
  - Each checkbox should be a concrete, verifiable deliverable
  - "Sensor reads correctly" is better than "Set up sensor"
  - Include hardware AND software tasks per phase
  - Don't delete completed phases -- they're the project history
-->

---

## Deployment Phase: Production Setup **NOT STARTED**

This phase takes the project from "works on the bench" to "runs unattended."

### System Configuration
- [ ] Create systemd service files for all processes
- [ ] Set restart policies (on-failure for app, always for critical services)
- [ ] Test automatic recovery from process crashes
- [ ] Configure filesystem (read-only root, tmpfs for volatile data)

### Remote Access (if applicable)
- [ ] SSH key-based access configured
- [ ] mDNS / hostname resolution working
- [ ] Firewall rules set (if network-exposed)

### Monitoring & Telemetry (if applicable)
- [ ] Battery/power monitoring active and logging
- [ ] Telemetry upload working (API, MQTT, or local log)
- [ ] Alerting configured for critical events

### Packaging
- [ ] Enclosure fitted, all cables secured
- [ ] Heat management verified (thermal throttling tested)
- [ ] Power supply stable under load

### Documentation
- [ ] ARCHITECTURE.md reflects final system design
- [ ] HARDWARE.md reflects final wiring and BOM
- [ ] README.md reflects final state
