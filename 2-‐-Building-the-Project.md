# 2 - Building the Project

This page describes how to compile the Argos SMD AT Kineis Firmware.

---

## Prerequisites

### Required Tools

| Tool | Description | Minimum Version |
|------|-------------|-----------------|
| **ARM GCC Toolchain** | `arm-none-eabi-gcc` compiler | 10.3 or later |
| **GNU Make** | Build automation | 4.0 or later |
| **Git** | Version control (for build info) | Any recent |

### Optional Tools

| Tool | Description |
|------|-------------|
| **STM32CubeIDE** | IDE-based development |
| **J-Link** | Debugging and flashing |
| **Doxygen** | Documentation generation |

### Installation (Windows - MSYS2)

```bash
pacman -S mingw-w64-x86_64-arm-none-eabi-gcc
pacman -S make git
```

### Installation (Linux/Ubuntu)

```bash
sudo apt install gcc-arm-none-eabi make git
```

---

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
# Default build (Debug, UART, GUI mode)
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

### Full Rebuild

```bash
# Clean and rebuild in release mode
make clean && make DEBUG=0 VERBOSE=0 -j20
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
| `APP` | `GUI`, `STDLN` | `GUI` | Application mode |

| Mode | Description |
|------|-------------|
| `GUI` | AT command mode via UART/SPI - responds to host commands |
| `STDLN` | Standalone mode - sends one message at startup autonomously |

```bash
# Build GUI application (default)
make APP=GUI -j20

# Build standalone application
make APP=STDLN -j20
```

### Communication Interface

| Variable | Values | Default | Description |
|----------|--------|---------|-------------|
| `COMM` | `UART`, `SPI` | `UART` | Host communication interface |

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
| `LPM` | `NONE`, `SLEEP`, `STOP`, `STANDBY`, `SHUTDOWN` | `NONE` | Deepest LPM supported |

| Mode | Current | RAM Retention | Wake Sources |
|------|---------|---------------|--------------|
| `NONE` | ~5mA | Full | - |
| `SLEEP` | ~1mA | Full | Any IRQ |
| `STOP` | ~10µA | Full | RTC, GPIO |
| `STANDBY` | ~1µA | SRAM2 only | RTC, WKUP pin (PB3) |
| `SHUTDOWN` | ~100nA | None | WKUP pin only |

```bash
# Build with no low power (default)
make LPM=NONE -j20

# Build with Stop mode support
make LPM=STOP -j20

# Build with Standby mode support
make LPM=STANDBY -j20
```

### Hardware Board Variant

| Variable | Values | Default | Description |
|----------|--------|---------|-------------|
| `KRD_BOARD` | `KRD_FW_MP`, `KRD_FW_LP` | `KRD_FW_MP` | Hardware variant |

| Variant | Description | PA Type | Max Power |
|---------|-------------|---------|-----------|
| `KRD_FW_MP` | Medium Power (with external GR5504 PA) | External | ~26 dBm |
| `KRD_FW_LP` | Low Power (internal PA only) | Internal HPA | ~22 dBm |

```bash
# Build for Medium Power board (default)
make KRD_BOARD=KRD_FW_MP -j20

# Build for Low Power board
make KRD_BOARD=KRD_FW_LP -j20
```

---

## Common Build Configurations

### Production Release (UART)

```bash
make clean && make DEBUG=0 VERBOSE=0 COMM=UART MAC_PRFL=BLIND LPM=STANDBY -j20
```

### Production Release (SPI)

```bash
make clean && make DEBUG=0 VERBOSE=0 COMM=SPI MAC_PRFL=BLIND LPM=STANDBY -j20
```

### Development Debug

```bash
make DEBUG=1 VERBOSE=1 COMM=UART MAC_PRFL=BASIC LPM=NONE -j20
```

### Standalone Tracker

```bash
make clean && make DEBUG=0 VERBOSE=0 APP=STDLN MAC_PRFL=BLIND LPM=STANDBY -j20
```

---

## Build Version String

The firmware automatically generates a version string based on build options:

```
<commit_hash>[*]_<flags>,<lib_versions>,<date>
```

**Example:** `d725755*_DVTx_gui_basic_Mp,libkineis_v2.0.0,libknsrf_wl_v1.0.0,Jan 16 2026_10:30:00`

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
| `_basic` | BASIC MAC profile |
| `_blind` | BLIND MAC profile |
| `_Mp` | Medium Power board |
| `_Lp` | Low Power board |
| `*` | Uncommitted changes in repo |

Check version via AT command:
```
AT+FW=?
+OK=d725755*_DVTx_gui_basic_Mp,...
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
| `*.lst` | Assembly listing files |
| `*.o` | Object files |

---

## Linker Configuration

### Linker Script

The project uses `STM32WL55XX_FLASH_CM4.ld` as the main linker script.

> **Note:** Other linker scripts (`STM32WL55CCUX_FLASH.ld`, `STM32WL55JCIX_FLASH.ld`) exist but may not be up to date.

### Memory Sections

The Kineis stack requires specific memory sections for proper operation:

| Section | Location | Purpose |
|---------|----------|---------|
| `.knsCtxtData` | SRAM2 | Kineis context (initialized) |
| `.knsCtxtBss` | SRAM2 | Kineis context (zeroed) |
| `.retentionRamData` | SRAM2 | Retention data (survives Standby) |
| `.retentionRamBss` | SRAM2 | Retention BSS |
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

## Project Structure

```
argos-smd-at-kineis-firmware/
├── Core/
│   ├── Inc/                    # STM32 HAL headers
│   └── Src/
│       ├── main.c              # Application entry point
│       ├── gpio.c              # GPIO configuration
│       ├── spi.c               # SPI peripheral init
│       ├── usart.c             # UART peripheral init
│       ├── rtc.c               # RTC configuration
│       ├── tim.c               # Timer configuration
│       ├── subghz.c            # SubGHz radio init
│       └── stm32wlxx_it.c      # Interrupt handlers
├── Drivers/
│   ├── CMSIS/                  # ARM CMSIS
│   └── STM32WLxx_HAL_Driver/   # STM32 HAL
├── Kineis/
│   ├── App/
│   │   ├── kns_app.c           # Main application logic
│   │   ├── Managers/
│   │   │   ├── MGR_AT_CMD/     # AT command parser (UART)
│   │   │   └── MGR_SPI_CMD/    # SPI command parser
│   │   ├── Mcu/
│   │   │   └── Src/
│   │   │       ├── mcu_at_console.c   # UART console driver
│   │   │       └── mcu_spi_driver.c   # SPI slave driver
│   │   ├── Kineis_os/
│   │   │   ├── KNS_OS/         # Cooperative scheduler
│   │   │   └── KNS_Q/          # Queue management
│   │   └── Libs/
│   │       ├── STRUTIL/        # String utilities
│   │       └── USERDATA/       # User data handling
│   ├── Appconf/                # Application configuration
│   ├── Doc/                    # Doxygen documentation
│   ├── Extdep/
│   │   ├── Conf/               # Stack configuration
│   │   ├── MGR_LOG/            # Logging manager
│   │   └── Mcu/
│   │       └── Src/
│   │           ├── mcu_misc.c  # PA control, TCXO
│   │           ├── mcu_nvm.c   # Flash/NVM operations
│   │           ├── mcu_aes.c   # AES encryption
│   │           ├── mcu_flash.c # Flash driver
│   │           └── mcu_tim.c   # Timer wrappers
│   ├── Lib/
│   │   ├── libkineis.a         # Pre-compiled Kineis stack
│   │   ├── libknsrf_wl.a       # Pre-compiled RF layer
│   │   └── *.h                 # API headers
│   └── Lpm/
│       └── Src/
│           ├── mgr_lpm.c       # LPM manager
│           ├── lpm.c           # LPM implementation
│           └── lpm_cli_kstk.c  # LPM CLI for Kineis stack
├── build/                      # Build output directory
├── Makefile
├── STM32WL55XX_FLASH_CM4.ld    # Linker script (use this one)
├── startup_stm32wl55xx_cm4.s   # Startup assembly
└── build_info.c                # Auto-generated version info
```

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

### Build Size Optimization

To reduce firmware size:

```bash
# Release build (smaller)
make DEBUG=0 VERBOSE=0 -j20

# Check size
arm-none-eabi-size build/argos-smd-at-kineis-firmware.elf
```

### Verbose Build Output

To see full compiler commands:

```bash
make V=1 -j20
```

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
            "label": "Build (Release SPI)",
            "type": "shell",
            "command": "make",
            "args": ["DEBUG=0", "VERBOSE=0", "COMM=SPI", "-j20"],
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
        },
        {
            "label": "Rebuild (Release)",
            "type": "shell",
            "command": "make clean && make DEBUG=0 VERBOSE=0 -j20",
            "group": "build",
            "problemMatcher": ["$gcc"]
        }
    ]
}
```

---

## Next Steps

- [Programming the Module](3-Programming-the-Module) - Flash the compiled firmware
- [AT Commands Reference](4-AT-Commands-Reference) - Test with AT commands
- [Developer Integration Guide](8-Developer-Integration-Guide) - Modify and extend
