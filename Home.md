# 📚 Argos SMD AT Kineis Firmware - Wiki

## Overview

This wiki provides comprehensive documentation for the **Argos SMD AT Kineis Firmware** repository.

A doxygen document can also be found inside /docs folder.

This firmware is designed for the STM32WL55xx-based Argos SMD module, providing satellite uplink communication via the Kineis/Argos network.

---

## Table of Contents

1. **[[Quick Start Guide]]** - Get up and running quickly
2. **[[Building the Project]]** - How to compile the firmware
3. **[[Programming the Module]]** - How to flash the firmware
4. **[[AT Commands Reference]]** - Complete list of AT commands
5. **[[Firmware Architecture]]** - Understanding the firmware structure
6. **[[Kineis Stack Integration]]** - Details about the Kineis stack
7. **[[Software Integration Guide]]** - Step-by-step integration (KINEIS-MU-24-0075)

---

## Key Features

- Compiles standalone or GUI (AT command) applications
- Supports periodic satellite message transmission
- Configurable MAC profiles (BASIC and BLIND)
- Low Power Mode (LPM) management
- Compatible with all Kineis modulations: LDA2, LDK, VLDA4
- Pre-certified by CLS/CNES

---

## Hardware Compatibility

- **Target MCU:** STM32WL55xx (Cortex-M4)
- **Power Amplifier:** GR5504 (up to 26 dBm)
- **Compatible Boards:**
  - Argos SMD Module
  - Wings-SMD (Feather breakout board)
  - KRD_MP (Kineis Reference Design)

---

## Related Resources

### Hardware Ecosystem

The Argos SMD firmware is part of a complete hardware/software ecosystem:

| Repository | Description | Wiki |
|------------|-------------|------|
| **argos-smd-hw** | SMD Module Hardware Design | [Wiki](https://github.com/arribada/argos-smd-hw/wiki) |
| **featherwings-argos-smd-hw** | Wings-SMD Breakout Board | [Wiki](https://github.com/arribada/featherwings-argos-smd-hw/wiki) |

**Hardware Repositories:**
- [SMD Module Hardware](https://github.com/arribada/argos-smd-hw)
- [Wings-SMD (Breakout)](https://github.com/arribada/featherwings-argos-smd-hw)

### Driver & Integration Examples

| Repository | Platform | Description |
|------------|----------|-------------|
| **argos-smd-test-arduino** | Arduino | AT command test code for certification |
| **argos-smd-driver-zephyr** | Zephyr RTOS | UART driver for nRF52840 Feather |

- [Arduino Sample](https://github.com/arribada/argos-smd-test-arduino)
- [Zephyr UART Driver](https://github.com/arribada/argos-smd-driver-zephyr)

### Software Tools (from CLS)

| Tool | Purpose | Notes |
|------|---------|-------|
| **KimGUI** | AT command interface | GUI for module configuration |
| **EmulSat** | RF testing | Use with Adalm-PLUTO SDR |

### External Documentation

- **Kineis Stack Integration Guide:** KINEIS-MU-24-0075 (provided by CLS)
- **Doxygen API Reference:** `Kineis/Doc/index.html` in repository
- **STM32WL55 Reference Manual:** [ST website](https://www.st.com/resource/en/reference_manual/rm0453-stm32wl5x-advanced-armbased-32bit-mcus-with-subghz-radio-solution-stmicroelectronics.pdf)

---

## Prerequisites

Before using this firmware, you must contact **CLS** (user office) to obtain:

1. **ID** - Device identifier
2. **ADDR** - 32-bit device address
3. **SECKEY** - Device Secret Key (16 bytes)
4. **Radio Configuration** - Encrypted configuration for your modulation

⚠️ **Warning:** These credentials are mandatory for operation on the Kineis/Argos network.

---

## Versions

| Version | Date | Description |
|---------|------|-------------|
| v1.2 | Dec 2025 | Kineis Stack 10.0.0 |
| v1.1 | 2025 | Bug fixes and improvements |
| v1.0 | 2024 | Initial release based on krd_fw_package_v8.5.1 |

---

## License

This project is licensed under the **GNU General Public License v3**.
