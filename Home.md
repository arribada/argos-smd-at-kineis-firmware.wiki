# Argos SMD AT Kineis Firmware - Wiki

> **Note:** This wiki reflects the **v2** firmware currently on the `v2` branch, under review and to be released soon. The `v2` branch introduces DOPPLER/UW_DOPPLER application modes, DFU bootloader, multi-board BSP support, and deploy mode. Until the release, refer to the `main` branch for the stable v1.x documentation.- Low Power Mode (LPM) management (SLEEP, STOP, STANDBY, SHUTDOWN)

## Overview

This wiki provides comprehensive documentation for the **Argos SMD AT Kineis Firmware** repository.

A Doxygen reference is generated with `make doc` into `Kineis/Doc/krd_fw/` (open `html/index.html`).

This firmware is designed for the STM32WL55xx-based Argos SMD module, providing satellite uplink communication via the Kineis/Argos network.

---

## Table of Contents

1. **[[Quick Start Guide|1-‐-Quick-Start-Guide]]** - Get up and running quickly
2. **[[Building the Project|2-‐-Building-the-Project]]** - How to compile the firmware
3. **[[Programming the Module|3-‐-Programming-the-Module]]** - How to flash the firmware
4. **[[AT Commands Reference|4-‐-AT-Commands-Reference]]** - Complete list of AT commands
5. **[[Firmware Architecture|5-‐-Firmware-Architecture]]** - Understanding the firmware structure
6. **[[Development Guide|6-‐-Development-guide]]** - How to modify and extend the firmware
7. **[[UW_DOPPLER Deep Dive|7-‐-UW_DOPPLER-Deep-Dive]]** - Sealed underwater tracker architecture, LPM strategy, SWS, gesture, TX scheduler
8. **[[Low Power Modes|8-‐-Low-Power-Modes]]** - LPM modes, `AT+LPM` force command, measured current, STANDBY vs SHUTDOWN
9. **[[Dev Container|9-‐-Dev-Container]]** - Optional reproducible Linux build/test/IDE environment (Docker), toolchain pinned to match the validated build
10. **[[BLIND Mode & TX Signaling|10-‐-BLIND-Mode-and-TX-Signaling]]** - MAC profiles (BASIC/BLIND), TX success/progress over UART & SPI, the frame handler, and the KIM backward-compatibility note

---

## Key Features

- **Multiple application modes:**
  - **GUI** - AT command interface (UART or SPI) for host-controlled operation
  - **STDLN** - Standalone one-shot transmission at startup
  - **DOPPLER** - Periodic satellite tracker (surface deployment, RTC or TPL5111 scheduling)
  - **UW_DOPPLER** - Autonomous underwater/surface tracker with Salt Water Switch (SWS)
- **Deploy mode** with 5s UART boot window for field reconfiguration
- Configurable MAC profiles (BASIC and BLIND)
- Low Power Mode (LPM) management (SLEEP, STOP, STANDBY, SHUTDOWN). v2 default build allows all modes (bitmap `0x0F`); STANDBY/SHUTDOWN are exited by a rising edge on PB3 (module pad P23), see [[Low Power Modes|8-‐-Low-Power-Modes]]
- Compatible with all Kineis modulations: LDA2, LDA2L, LDK, VLDA4
- **DFU Bootloader** for firmware updates via UART or SPI
- Pre-certified by CLS/CNES
- Robustness: IWDG watchdog, crash loop detection, event logging, NVM with CRC32

---

## Hardware Compatibility

- **Target MCU:** STM32WL55xx (Cortex-M4)
- **Power Amplifier:** GR5504 (up to 26 dBm)
- **Compatible Boards:**

| Board | Define | External PA | LED | Reed | VBAT ADC | MCU_DONE |
|-------|--------|:-----------:|:---:|:----:|:--------:|:--------:|
| SMD_PA | `SMD_PA` | Yes | No | No | No | No |
| SMD_NOPA | `SMD_NOPA` | No | No | No | No | No |
| SMD_STDALONE | `SMD_STDALONE` | Yes | Yes | Yes | Yes | Yes |
| SMD_OP | `SMD_OP` | Yes | No | No | No | No |

- **Carrier Boards:**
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

**Warning:** These credentials are mandatory for operation on the Kineis/Argos network.

---

## Versions

| Version | Date | Description |
|---------|------|-------------|
| v2.0 | Mar 2026 | DOPPLER/UW_DOPPLER apps, DFU bootloader, deploy mode, multi-board BSP |
| v1.2 | Dec 2025 | Kineis Stack 10.0.0 |
| v1.1 | 2025 | Bug fixes and improvements |
| v1.0 | 2024 | Initial release based on krd_fw_package_v8.5.1 |

---

## License

This project is licensed under the **GNU General Public License v3**.
