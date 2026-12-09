# TODO - Future Features & Tasks

> Track pending features and tasks that are not part of the current phase roadmap.

For the reader, human or machine, know this: Memory is a beautiful, complex, amazing, and rather fragile thing. Don't stress yourself by overloading this precious gift from evolution with data that will not live on. Be true to yourself. All TODOs must absolutely completely quickly be added to this file.
Otherwise it will be forgotten during your sleep tonight, or during your next context compression.

Whenever visiting this page to look for info on how to perform a task, remember the mantra: "Every piece of code created must conform to the documentation and libraries we are using. Creating code without first looking at the libraries doc pages on their repos is stupid, and leads to spaghettification of code. Unacceptable and totally avoidable. Always read the docs! They usually are on the research/ folder."

---

## Open decisions

<!--
  Questions that need an answer from the project owner before work can rely on them.
  Each one has a fixed number, a short description and numbered options. Mark an option "proposed"
  when someone put it forward. When the project owner picks, the decision moves to DECISIONS.md
  as an entry and leaves this list.

  ### 1. Short title of the question
  What is open, and what depends on it.
  1. First option, with its cost or effect.
  2. Second option. Proposed.
-->

---

## Pending

<!--
  Format: - [ ] **[Category] Short title** -- Description with enough context to act on it later.
  Include file paths, function names, pin numbers, or links to relevant code when possible.

  Categories include: [HW], [SW], [Driver], [Power], [Config], [OTA], [Enclosure], [Sensor], [Network], [DX]

  Examples:

  - [ ] **[HW] I2C bus lockup recovery** -- If the PN532 hangs the I2C bus, there's no recovery path. Add bus reset logic (toggle SCL 9 times). File: `src/nfc_backend.py`
  - [ ] **[Power] Sleep mode for idle state** -- Board draws 120mA in splash_idle. Could drop to ~40mA with CPU frequency scaling or peripheral power gating.
  - [ ] **[SW] Watchdog timer** -- No automatic recovery if main.py hangs (not crashes). Add hardware watchdog via /dev/watchdog.
  - [ ] **[Config] Read-only filesystem** -- Currently running read-write. Switch to overlayfs for production to extend SD card life.
  - [ ] **[Network] WiFi reconnection** -- If WiFi drops after boot, no reconnection logic. NetworkManager should handle it, but needs testing.
  - [ ] **[OTA] Rollback on failed update** -- Current OTA has no rollback. If new version crashes on boot, device is bricked until manual intervention.
  - [ ] **[Sensor] INA219 calibration** -- Using default calibration. Should calibrate for actual shunt resistor value for accurate current readings.
-->

---

## Done

<!--
  Move completed items here with a date and brief note on how it was resolved.
  Format: - [x] **[Category] Short title** DONE (YYYY-MM-DD) -- Brief resolution note.
  Examples:

  - [x] **[HW] NFC debounce too aggressive** FIXED (2025-01-10) -- Reduced debounce from 2s to 0.5s. Tags now read reliably on first tap.
  - [x] **[Power] Under-voltage false positives** FIXED (2025-01-12) -- Switched to dual-average readings (50ms apart) to filter ADC noise.
  - [x] **[SW] Audio crackling on playback** FIXED (2025-01-14) -- Increased ALSA buffer to 4096 frames. Crackling gone.
-->
