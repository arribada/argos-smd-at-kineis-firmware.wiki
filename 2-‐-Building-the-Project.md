This page describes how to compile the Argos SMD AT Kineis Firmware.

---

## Prerequisites

### Required Tools

| Tool | Description | Minimum Version |
|------|-------------|-----------------|
| **ARM GCC Toolchain** | `arm-none-eabi-gcc` compiler | 10.3 or later |
| **GNU Make** | Build automation | 4.0 or later |
| **Git** | Version control (for build info) | Any recent |
| **Python 3** | DFU binary tools | 3.6 or later |

### Optional Tools

| Tool | Description |
|------|-------------|
| **STM32CubeIDE** | IDE-based development |
| **J-Link** | Debugging and flashing |
| **Doxygen** | Documentation generation |

### Installation (Windows - MSYS2)

```bash
pacman -S mingw-w64-x86_64-arm-none-eabi-gcc
pacman -S make git python
```

### Installation (Linux/Ubuntu)

```bash
sudo apt install gcc-arm-none-eabi make git python3
```

---

### Installation (Dev Container)

Prefer a zero-setup, reproducible toolchain? Build and unit-test inside a container (Docker) instead of installing the toolchain locally - see **[[Dev Container|9-‐-Dev-Container]]**.

## Quick Start

### Clone and Build

```bash
git clone https://github.com/arribada/argos-smd-at-kineis-firmware.git
cd argos-smd-at-kineis-firmware
make -j20
```

The output files are generated in the `build/` directory.

---

## Build Commands Reference

### Basic Commands

```bash
# Default build (Debug, UART, GUI mode, SMD_PA board)
make -j20

# Clean build artifacts
make clean

# Rebuild from scratch
make clean && make -j20
```

### Release Builds

```bash
# Release build (optimized, minimal logging)
make DEBUG=0 VERBOSE=0 -j20

# Release build with SPI interface
make DEBUG=0 VERBOSE=0 COMM=SPI -j20
```

### Bootloader Build

```bash
# Build bootloader only
make bootloader

# Build combined firmware (app + bootloader).
# Pass the SAME flags as the app build: the bootloader protocol and
# UART-DFU baud are derived from APP/COMM (BOARD=SMD_STDALONE defaults to 115200).
make APP=GUI COMM=UART -j20 full

# Clean bootloader
make bootloader-clean
```

### DFU Binary

```bash
# Generate DFU binary (for firmware update via bootloader)
make dfu
```

---

## Makefile Configuration Options

### Debug and Logging

| Variable | Values | Default | Description |
|----------|--------|---------|-------------|
| `DEBUG` | `0`, `1` | `1` | Enable debug build (`-Og -g`) |
| `VERBOSE` | `0`, `1` | `1` | Enable verbose logging |

```bash
# Debug build with verbose logs (default)
make DEBUG=1 VERBOSE=1 -j20

# Release build with minimal logs
make DEBUG=0 VERBOSE=0 -j20
```

### Application Mode

| Variable | Values | Default | Description |
|----------|--------|---------|-------------|
| `APP` | `GUI`, `STDLN`, `UW_DOPPLER`, `DOPPLER` | `GUI` | Application mode |

| Mode | Description |
|------|-------------|
| `GUI` | AT command mode via UART/SPI - responds to host commands |
| `STDLN` | Standalone mode - sends one message at startup autonomously |
| `UW_DOPPLER` | Underwater tracker - SWS-based surface detection with satellite TX |
| `DOPPLER` | Surface tracker - periodic satellite TX with RTC or TPL5111 scheduling |

```bash
# Build GUI application (default)
make APP=GUI -j20

# Build standalone application
make APP=STDLN -j20

# Build underwater tracker (requires SMD_STDALONE board)
make APP=UW_DOPPLER BOARD=SMD_STDALONE -j20

# Build surface tracker for SMD_OP deployment
make APP=DOPPLER BOARD=SMD_OP LPM=SHUTDOWN -j20

# Build surface tracker for SMD_STDALONE (has TPL5111)
make APP=DOPPLER BOARD=SMD_STDALONE -j20
```

> **Note:** DOPPLER on boards without MCU_DONE (SMD_PA, SMD_NOPA, SMD_OP) requires `LPM=SHUTDOWN` for RTC-based deep sleep between sequences.

### Board Selection

| Variable | Values | Default | Description |
|----------|--------|---------|-------------|
| `BOARD` | `SMD_PA`, `SMD_NOPA`, `SMD_STDALONE`, `SMD_OP` | `SMD_PA` | Hardware board variant |

| Board | External PA | LED RGB | Reed Switch | VBAT ADC | MCU_DONE (TPL5111) |
|-------|:-----------:|:-------:|:-----------:|:--------:|:------------------:|
| `SMD_PA` | Yes | No | No | No | No |
| `SMD_NOPA` | No | No | No | No | No |
| `SMD_STDALONE` | Yes | Yes | Yes | Yes | Yes |
| `SMD_OP` | Yes | No | No | No | No |

```bash
# Build for SMD_PA board (default)
make BOARD=SMD_PA -j20

# Build for standalone board (LED, reed switch, battery monitoring)
make BOARD=SMD_STDALONE -j20

# Build for operational board
make BOARD=SMD_OP -j20
```

### Communication Interface

| Variable | Values | Default | Description |
|----------|--------|---------|-------------|
| `COMM` | `UART`, `SPI` | `UART` | Host communication interface. UART builds: AT commands on LPUART1 (PA2 TX pad P5, PA3 RX pad P4) at 9600 8N1 (115200 for `APP=UW_DOPPLER`). SPI builds: SPI1 slave, LPUART1 becomes a 115200 log console. `COMM=SPI` is rejected for DOPPLER and UW_DOPPLER. |

```bash
# Build with UART interface (default)
make COMM=UART -j20

# Build with SPI interface
make COMM=SPI -j20
```

### MAC Profile

| Variable | Values | Default | Description |
|----------|--------|---------|-------------|
| `MAC_PRFL` | `BASIC`, `BLIND` | `BASIC` | Kineis MAC profile |

| Profile | Description |
|---------|-------------|
| `BASIC` | Immediate TX, single transmission, application controls timing |
| `BLIND` | Scheduled TX with automatic retransmissions |

```bash
# Build with BASIC MAC profile (default)
make MAC_PRFL=BASIC -j20

# Build with BLIND MAC profile
make MAC_PRFL=BLIND -j20
```

### Low Power Mode

| Variable | Values | Default | Description |
|----------|--------|---------|-------------|
| `LPM` | `NONE`, `SLEEP`, `STOP`, `STANDBY`, `SHUTDOWN` | `SHUTDOWN` (v2), `SLEEP` (main) | Deepest LPM compiled in. Sets the boot default of the allowed bitmap (SHUTDOWN build: `0x0F`). The host can restrict it at runtime with `AT+LPM`. |

| Mode | Measured current (SMD_PA, see [[Low Power Modes|8-‐-Low-Power-Modes]]) | RAM retention | Wake sources | Exit |
|------|---------|---------------|--------------|------|
| `NONE` | ~5.5 mA | Full | - | - |
| `SLEEP` | ~2.5 mA | Full | Any IRQ | resume |
| `STOP` (STOP2) | ~1.4 mA (radio kept powered) | Full | RTC, EXTI (UART RX; NSS PA15 falling edge in SPI builds) | resume |
| `STANDBY` | ~1 uA | SRAM2 only | PB3 rising edge (WKUP3, pad P23), RTC, NRST, IWDG (DOPPLER/UW_DOPPLER only) | cold boot |
| `SHUTDOWN` | ~1 uA | None | PB3 rising edge (WKUP3, pad P23), RTC, NRST | cold boot |

```bash
# Default build: all modes compiled in (LPM=SHUTDOWN)
make -j20

# Build with low power disabled
make LPM=NONE -j20

# Build with Stop mode support
make LPM=STOP -j20

# Build with Shutdown for DOPPLER (required for boards without MCU_DONE)
make APP=DOPPLER BOARD=SMD_OP LPM=SHUTDOWN -j20
```

---

## Common Build Configurations

### GUI - Production Release (UART)

```bash
make clean && make DEBUG=0 VERBOSE=0 APP=GUI COMM=UART MAC_PRFL=BASIC -j20 full
```

### GUI - Production Release (SPI)

```bash
make clean && make DEBUG=0 VERBOSE=0 APP=GUI COMM=SPI MAC_PRFL=BASIC -j20 full
```

### DOPPLER Tracker - SMD_OP Deployment

```bash
make clean && make DEBUG=0 VERBOSE=0 APP=DOPPLER BOARD=SMD_OP LPM=SHUTDOWN MAC_PRFL=BASIC -j20
```

### DOPPLER Tracker - SMD_STDALONE (with TPL5111)

```bash
make clean && make DEBUG=0 VERBOSE=0 APP=DOPPLER BOARD=SMD_STDALONE MAC_PRFL=BASIC -j20
```

### UW_DOPPLER Underwater Tracker

```bash
make clean && make BOARD=SMD_STDALONE APP=UW_DOPPLER COMM=UART VERBOSE=0 DEBUG=0 MAC_PRFL=BASIC -j20 full
```

> **Do not add `REED_WKUP3_WIRE=1` for potted units.** This flag makes the magnet power-off a true SHUTDOWN that only a rising edge on PB3 can wake. On the current power-latch hardware this can reboot-loop on battery, or leave a unit that only NRST/SWD can recover if the PB3 wire is faulty. Without the flag (default), the power-off cuts the power latch and, if VDD stays up, parks in STOP2 where the magnet (PB6) restarts the unit (about 3 uA).

### Combined Firmware (App + Bootloader)

```bash
# Build app + bootloader in one step
make clean && make DEBUG=0 VERBOSE=0 APP=GUI COMM=UART -j20 full
```

### Development Debug

```bash
make DEBUG=1 VERBOSE=1 COMM=UART MAC_PRFL=BASIC LPM=NONE -j20
```

---

## Build Version String

The firmware automatically generates a version string based on build options:

```
<commit_hash>[*]_<flags>,<lib_versions>,<date>
```

**Example:** `adf10a7_DVTx_doppler_basic_Op_Uart,libkineis_v2.0.0,libknsrf_wl_v1.0.0,Mar 25 2026`

| Flag | Meaning |
|------|---------|
| `D` | Debug build |
| `V` | Verbose logging |
| `Tx` | TX only (no RX stack) |
| `Trx` | TX and RX enabled |
| `Slp` | Sleep LPM |
| `Stp` | Stop LPM |
| `Stdb` | Standby LPM |
| `Shtdwn` | Shutdown LPM |
| `_gui` | GUI application |
| `_stdln` | Standalone application |
| `_uw_doppler` | UW_DOPPLER application |
| `_doppler` | DOPPLER application |
| `_basic` | BASIC MAC profile |
| `_blind` | BLIND MAC profile |
| `_Pa` | SMD_PA board |
| `_NoPa` | SMD_NOPA board |
| `_StdAlone` | SMD_STDALONE board |
| `_Op` | SMD_OP board |
| `_Uart` | UART communication |
| `_Spi` | SPI communication |
| `_SmpsByp` | SMPS bypass TX |
| `*` | Uncommitted changes in repo |

Check version via AT command:
```
AT+FW=?
+FW=adf10a7_DVTx_doppler_basic_Op_Uart,...
```

---

## Generated Output Files

After successful build, files are generated in `build/`:

| File | Description |
|------|-------------|
| `argos-smd-at-kineis-firmware.elf` | ELF executable (for debugging) |
| `argos-smd-at-kineis-firmware.bin` | Binary file (for flashing) |
| `argos-smd-at-kineis-firmware.hex` | Intel HEX file (for J-Link) |
| `argos-smd-at-kineis-firmware.map` | Memory map file |
| `argos-smd-at-kineis-firmware_full.bin` | Combined app + bootloader binary |
| `argos-smd-at-kineis-firmware_full.hex` | Combined app + bootloader HEX |
| `argos-smd-at-kineis-firmware_dfu.bin` | DFU binary (for firmware update via bootloader) |

---

## Linker Configuration

### Linker Scripts

| Script | Description |
|--------|-------------|
| `STM32WL55XX_FLASH_APP.ld` | Application linked in front of the DFU bootloader (200 KB app + 4 KB post-mortem log page). Only linker script in v2. |

### Flash Memory Layout (with bootloader)

```
0x08000000 ┌──────────────────────┐
           │   Application        │  204 KB (102 pages)
           │   (code + ISR + hdr) │
0x08033000 ├──────────────────────┤
           │   DFU Bootloader     │  32 KB (16 pages)
0x0803B000 ├──────────────────────┤
           │   Flash User Data    │  20 KB (preserved across updates)
           │   (Kineis NVM, config)│
0x08040000 └──────────────────────┘
```

### Memory Sections

The Kineis stack requires specific memory sections for proper operation:

| Section | Location | Purpose |
|---------|----------|---------|
| `.knsCtxtData` | SRAM2 | Kineis context (initialized) |
| `.knsCtxtBss` | SRAM2 | Kineis context (zeroed) |
| `.retentionRamData` | SRAM2 | Retention data (survives warm resets) |
| `.retentionRamBss` | SRAM2 | Retention BSS (event log, SWS baselines) |
| `.lpmSection` | RTC Backup | LPM state (survives Standby) |
| `.msgCntSectionData` | RTC Backup | Message counter (critical) |

### Whole-Archive Linking

The Kineis libraries use weak symbols and must be linked with `--whole-archive`:

```makefile
$(CC) $(OBJECTS) -L$(KINEIS_DIR)/Lib/. \
    -Wl,--whole-archive -lkineis -lknsrf_wl -Wl,--no-whole-archive \
    $(LDFLAGS) -o $@
```

> **Important:** Without `--whole-archive`, the linker may not include required symbols, causing runtime failures.

---

## Documentation Generation

Generate Doxygen documentation:

```bash
make doc
```

Output is generated in `Kineis/Doc/krd_fw/`. Open `index.html` in a browser.

Clean documentation:

```bash
make doc_clean
```

---

## Troubleshooting

### Common Build Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `arm-none-eabi-gcc: not found` | Toolchain not in PATH | Install ARM GCC and add to PATH |
| `undefined reference to KNS_*` | Missing `--whole-archive` | Check linker flags |
| `region FLASH overflowed` | Code too large | Use `DEBUG=0`, reduce `LOG_LEVEL` |
| `region RAM overflowed` | Too much RAM usage | Check stack size, reduce buffers |
| `No rule to make target` | Missing source file | Check file paths in Makefile |
| `#error DOPPLER without MCU_DONE requires LPM=SHUTDOWN` | DOPPLER on board without TPL5111 | Add `LPM=SHUTDOWN` to build command |
| Build or runtime errors with `APP=UW_DOPPLER` | UW_DOPPLER built for another board | UW_DOPPLER is supported on `BOARD=SMD_STDALONE` only (reed switch, LED, SWS hardware) |

### Build Size Optimization

To reduce firmware size:

```bash
# Release build (smaller)
make DEBUG=0 VERBOSE=0 -j20

# Check size
arm-none-eabi-size build/argos-smd-at-kineis-firmware.elf
```

### Verbose Build Output

Full compiler command lines are always printed (the compile rules are not silenced). Build without `-j` to keep them in order:

````bash
make
````

---

## VS Code Integration

### tasks.json Example

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Build (Debug)",
            "type": "shell",
            "command": "make",
            "args": ["DEBUG=1", "VERBOSE=1", "-j20"],
            "group": {"kind": "build", "isDefault": true},
            "problemMatcher": ["$gcc"]
        },
        {
            "label": "Build (Release)",
            "type": "shell",
            "command": "make",
            "args": ["DEBUG=0", "VERBOSE=0", "-j20"],
            "group": "build",
            "problemMatcher": ["$gcc"]
        },
        {
            "label": "Build DOPPLER/SMD_OP",
            "type": "shell",
            "command": "make",
            "args": ["APP=DOPPLER", "BOARD=SMD_OP", "LPM=SHUTDOWN", "DEBUG=0", "VERBOSE=0", "-j20"],
            "group": "build",
            "problemMatcher": ["$gcc"]
        },
        {
            "label": "Build UW_DOPPLER/SMD_STDALONE",
            "type": "shell",
            "command": "make",
            "args": ["APP=UW_DOPPLER", "BOARD=SMD_STDALONE", "DEBUG=0", "VERBOSE=0", "-j20"],
            "group": "build",
            "problemMatcher": ["$gcc"]
        },
        {
            "label": "Build Full (App + Bootloader)",
            "type": "shell",
            "command": "make full",
            "group": "build",
            "problemMatcher": ["$gcc"]
        },
        {
            "label": "Clean",
            "type": "shell",
            "command": "make",
            "args": ["clean"],
            "group": "build",
            "problemMatcher": []
        }
    ]
}
```

---

## Next Steps

- [Programming the Module](3-‐-Programming-the-Module) - Flash the compiled firmware
- [AT Commands Reference](4-‐-AT-Commands-Reference) - Test with AT commands
- [Development Guide](6-‐-Development-guide) - Modify and extend
