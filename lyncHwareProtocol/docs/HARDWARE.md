# {{PROJECT_NAME}} -- Hardware Reference

**Last Updated:** {{DATE}}

This document is the single source of truth for all hardware in the project. If a wire is connected, a sensor is attached, or a pin is in use, it must be documented here. AI context gets compressed, sessions end. This file is what survives.

---

## Board Specification

| Property         | Value                                                   |
| ---------------- | ------------------------------------------------------- |
| Board            | {{BOARD_NAME}}                                          |
| SoC / MCU        | {{SOC_MCU}}                                             |
| CPU              | {{CPU_SPEC}}                                            |
| RAM              | {{RAM_SPEC}}                                            |
| Storage          | {{STORAGE_SPEC}}                                        |
| GPIO pins        | {{GPIO_COUNT}} ({{USABLE_COUNT}} usable)                |
| I2C buses        | {{I2C_BUSES}}                                           |
| SPI buses        | {{SPI_BUSES}}                                           |
| UART             | {{UART_COUNT}}                                          |
| USB              | {{USB_PORTS}}                                           |
| WiFi             | {{WIFI_SPEC}}                                           |
| Bluetooth        | {{BT_SPEC}}                                             |
| Operating system | {{OS_VERSION}}                                          |
| Kernel           | {{KERNEL_VERSION}}                                      |

---

## Pin Assignment Map

<!--
  Document EVERY pin that is in use. This prevents conflicts and makes wiring reproducible.
  Use the board's GPIO numbering (BCM for Raspberry Pi, GPIO number for ESP32, etc.)
-->

| GPIO / Pin | Function         | Direction  | Pull       | Connected To           | Notes                          |
| ---------- | ---------------- | ---------- | ---------- | ---------------------- | ------------------------------ |
| {{PIN}}    | {{FUNCTION}}     | IN / OUT   | UP/DOWN/-- | {{PERIPHERAL}}         | {{NOTES}}                      |

<!--
  Examples:
  | GPIO2 (SDA1) | I2C Data       | Bidirectional | UP         | PN532, INA219          | Shared I2C bus                 |
  | GPIO3 (SCL1) | I2C Clock      | OUT            | UP         | PN532, INA219          | Shared I2C bus                 |
  | GPIO17       | Mute button    | IN             | UP         | Tactile switch to GND  | Active-low, 50ms debounce      |
  | GPIO18       | Status LED     | OUT            | --         | LED + 330Ω to GND      | PWM-capable                    |
  | USB0         | Audio I/O      | --             | --         | USB sound card         | hw:1,0 (mic), hw:1,0 (spk)    |
  | /dev/ttyUSB0 | Serial display | OUT            | --         | LED matrix controller  | 115200 baud, 8N1               |
-->

### Reserved / Unavailable Pins

<!--
  List pins that cannot be used (system functions, boot config, etc.)
  | GPIO0, GPIO1  | I2C0 (EEPROM)  | Reserved for HAT identification              |
  | GPIO14, GPIO15 | UART0          | Reserved for serial console (if enabled)     |
-->

---

## I2C Devices

| Address | Device           | Library                    | Bus       | Notes                          |
| ------- | ---------------- | -------------------------- | --------- | ------------------------------ |
| {{ADDR}}| {{DEVICE}}       | {{LIBRARY}}                | {{BUS}}   | {{NOTES}}                      |

<!--
  Examples:
  | 0x24    | PN532 NFC        | adafruit-circuitpython-pn532 | /dev/i2c-1 | IRQ not wired, polling mode |
  | 0x43    | INA219 power     | pi-ina219                    | /dev/i2c-1 | Shunt: 0.1Ω, max 3.2A      |
  | 0x3C    | SSD1306 OLED     | adafruit-circuitpython-ssd1306 | /dev/i2c-1 | 128x64, 400kHz           |

  Run `i2cdetect -y 1` to verify addresses match.
-->

---

## SPI Devices

<!--
  | Bus  | CS Pin | Device        | Library          | Clock   | Mode | Notes              |
  | SPI0 | CE0    | MCP3008 ADC   | spidev           | 1MHz    | 0    | 8-channel, 10-bit  |
-->

---

## Serial / UART Devices

<!--
  | Port          | Baud   | Format | Connected To       | Notes                          |
  | /dev/ttyUSB0  | 115200 | 8N1    | LED matrix MCU     | FTDI adapter, 3.3V logic       |
  | /dev/ttyAMA0  | 9600   | 8N1    | GPS module         | Disable serial console first   |
-->

---

## USB Devices

<!--
  | Port   | Device              | Driver         | Notes                          |
  | USB0   | USB sound card      | snd-usb-audio  | hw:1,0 -- mic + speaker        |
  | USB1   | FTDI serial adapter | ftdi_sio       | /dev/ttyUSB0                   |
-->

---

## Power System

| Property                | Value                                                  |
| ----------------------- | ------------------------------------------------------ |
| Power source            | {{POWER_SOURCE}}                                       |
| Nominal voltage         | {{VOLTAGE}}                                            |
| Capacity                | {{CAPACITY}}                                           |
| Charging                | {{CHARGING_METHOD}}                                    |
| Monitoring              | {{MONITORING}} (e.g. INA219 on I2C, ADC pin)           |
| Low battery threshold   | {{LOW_THRESHOLD}}                                      |
| Critical threshold      | {{CRITICAL_THRESHOLD}}                                 |
| Shutdown trigger        | {{SHUTDOWN_TRIGGER}}                                   |

<!--
  Examples:
  | Power source            | LiPo 3.7V 2000mAh single cell                         |
  | Nominal voltage         | 3.7V (4.2V full, 3.0V empty)                          |
  | Charging                | TP4056 module, micro-USB input                         |
  | Monitoring              | INA219 on I2C addr 0x43, polled every 30s              |
  | Low battery threshold   | 3.3V (display warning)                                 |
  | Critical threshold      | 3.1V (graceful shutdown)                               |
  | Shutdown trigger        | Under-voltage flag OR voltage < 3.0V (immediate off)   |

  For USB-powered projects, you can simplify this section.
-->

---

## Bill of Materials (BOM)

| Qty | Component            | Specification              | Source          | Unit Cost | Notes              |
| --- | -------------------- | -------------------------- | --------------- | --------- | ------------------ |
| {{QTY}} | {{COMPONENT}}   | {{SPEC}}                   | {{SOURCE}}      | {{COST}}  | {{NOTES}}          |

<!--
  Examples:
  | 1   | Raspberry Pi Zero W  | v1.1, BCM2835, 512MB       | Amazon          | €15       | Main board         |
  | 1   | PN532 NFC module     | I2C/SPI, 13.56MHz          | AliExpress      | €4        | Blue breakout board |
  | 1   | INA219 breakout      | I2C, 0-26V, 0-3.2A        | Amazon          | €3        | Battery monitoring |
  | 1   | LiPo battery         | 3.7V 2000mAh              | Amazon          | €8        | JST-PH connector   |
  | 1   | TP4056 charger       | Micro-USB, 1A charge rate  | AliExpress      | €1        | With protection    |
  | 1   | USB sound card       | C-Media CM108              | Amazon          | €5        | Mic + speaker out  |
  | 1   | Tactile button       | 6mm, through-hole          | Parts bin       | €0.10     | Mute button        |
  | 5   | Dupont wires         | Female-female, 20cm        | Parts bin       | --        | I2C + GPIO         |
-->

---

## OS & System Configuration

<!--
  Document any system-level configuration that deviates from the default OS install.
  This section makes it possible to reproduce the setup from a fresh SD card.

  Examples:
  ### Enabled interfaces
  - I2C: `sudo raspi-config nonint do_i2c 0`
  - SPI: (disabled, not needed)
  - Serial console: disabled (`raspi-config` -> Interface -> Serial -> No)
  - Camera: (disabled)

  ### System packages
  ```bash
  sudo apt install -y python3-venv python3-dev libasound2-dev i2c-tools
  ```

  ### Python virtual environment
  ```bash
  python3 -m venv ~/env
  source ~/env/bin/activate
  pip install -r requirements.txt
  ```

  ### Systemd services
  - `project.service` -- main application (Restart=on-failure)
  - `battery.service` -- battery monitor (Restart=always)

  ### Filesystem
  - Root: read-only (overlayfs) in production, read-write for development
  - /tmp: tmpfs (volatile, logs and runtime data)
  - /home/user/config: read-write partition for persistent config

  ### Network
  - WiFi: managed by NetworkManager / wpa_supplicant
  - Static IP: (if applicable)
  - mDNS: avahi-daemon for `hostname.local` resolution
-->

---

## Wiring Diagram

<!--
  If you have a visual wiring diagram (Fritzing, KiCad, hand-drawn photo), reference it here:
  ![Wiring diagram](../assets/wiring-diagram.png)

  If no image exists, describe the wiring in text:

  ```
  Raspberry Pi Zero W
  ├── GPIO2 (SDA) ──── PN532 SDA ──── INA219 SDA  (shared I2C bus, 3.3V pull-ups on board)
  ├── GPIO3 (SCL) ──── PN532 SCL ──── INA219 SCL
  ├── GPIO17 ────────── Button ──────── GND  (internal pull-up enabled)
  ├── USB ────────────── USB sound card (mic + speaker)
  └── Micro-USB ─────── TP4056 charger ──── LiPo battery
  ```
-->
