# 2 - Building the Project

This page describes how to compile the Argos SMD AT Kineis Firmware.

---

## Prerequisites

### Required Tools

- **ARM GCC Toolchain** (arm-none-eabi-gcc)
- **GNU Make**
- **STM32CubeIDE** (optional, for IDE-based development)

### Recommended Versions

- ARM GCC: 10.3 or later
- STM32CubeIDE: 1.12.0 or later

---

## Method 1: Building from Terminal (Makefile)

### 1. Clone the Repository

```bash
git clone https://github.com/arribada/argos-smd-at-kineis-firmware.git
cd argos-smd-at-kineis-firmware
```

### 2. Clean Previous Build

```bash
make clean
```

### 3. Build the Firmware

```bash
make
```

The output binary will be generated in the build directory.

---

## Method 2: Building from STM32CubeIDE

### 1. Install STM32CubeIDE

Download and install from: https://www.st.com/en/development-tools/stm32cubeide.html

### 2. Import the Project

1. Open STM32CubeIDE
2. File > Import > Existing Projects into Workspace
3. Select the repository root directory
4. Click Finish

### 3. Clean and Build

1. Project > Clean... (select the project)
2. Project > Build Project

The binary file will be generated in the `Debug/` or `Release/` folder.

---

## Compilation Flags

The Makefile supports several configuration options:

### Application Mode

| Flag | Description |
|------|-------------|
| `APP_MODE=GUI` | AT command mode (default) |
| `APP_MODE=STANDALONE` | Autonomous operation mode |

### MAC Profile

| Flag | Description |
|------|-------------|
| `MAC_PROFILE=BASIC` | Basic MAC profile - immediate TX |
| `MAC_PROFILE=BLIND` | Blind MAC profile - scheduled TX with repetitions |

### Log Level

| Flag | Description |
|------|-------------|
| `LOG_LEVEL=0` | No logging |
| `LOG_LEVEL=1` | Error only |
| `LOG_LEVEL=2` | Warning + Error |
| `LOG_LEVEL=3` | Info + Warning + Error |
| `LOG_LEVEL=4` | Debug (all) |

### Low Power Mode

| Flag | Description |
|------|-------------|
| `LPM_LEVEL=0` | LPM disabled |
| `LPM_LEVEL=1` | Sleep mode |
| `LPM_LEVEL=2` | Stop mode |
| `LPM_LEVEL=4` | Standby mode |
| `LPM_LEVEL=8` | Shutdown mode |

### Board Type

| Flag | Description |
|------|-------------|
| `BOARD=ARGOS_SMD` | Argos SMD Module |
| `BOARD=KRD_MP` | Kineis Reference Design |

### Example Build Command

```bash
make APP_MODE=GUI MAC_PROFILE=BLIND LOG_LEVEL=3 LPM_LEVEL=2 BOARD=ARGOS_SMD
```

---

## Linker Configuration

The project uses custom linker scripts for STM32WL55xx:

- `STM32WL55XX_FLASH_CM4.ld` - Used this one `STM32WL55CCUX_FLASH.ld` and `STM32WL55JCIX_FLASH.ld` are not up to date.

### Memory Sections

The Kineis stack requires specific memory sections:

- `.knsCtxtData` / `.knsCtxtBss` - Kineis context (RAM2 - backup SRAM)
- `.retentionRamData` / `.retentionRamBss` - Retention data
- `.lpmSection` - Low power mode context (RTC backup registers)
- `.msgCntSectionData` - Message counter (persistent)

⚠️ **Important:** When linking, use the `--whole-archive` option for the Kineis library:

```makefile
$(CC) $(OBJECTS) -L$(KINEIS_DIR)/Lib/. -Wl,--whole-archive -lkineis -Wl,--no-whole-archive $(LDFLAGS) -o $@
```

---

## Project Structure

```
argos-smd-at-kineis-firmware/
├── Application/
│   └── User/                    # Minimal - mostly empty
├── Core/                        # STM32 HAL configuration
│   ├── Inc/                     # HAL headers
│   └── Src/                     # HAL sources (main.c, interrupts, etc.)
├── Drivers/                     # STM32 HAL & CMSIS
├── Kineis/                      # Main application code
│   └── App/                     # AT commands, application logic
│   └── Appconf/                 # Application configuration
│   └── Doc/                     # Doxygen documentation (index.html)
│   └── Extdep/                  # External dependencies (MCU wrappers)
│   └── Lib/                     # libkineis.a (pre-compiled stack)
│   └── Lpm/                     # Low Power Mode management
├── README.md
└── version.txt

```

---

## Troubleshooting

### Build Errors

**Error: arm-none-eabi-gcc not found**
- Install ARM GCC toolchain and add to PATH

**Error: undefined reference to KNS_***
- Ensure `--whole-archive` flag is used for libkineis.a

**Error: memory region overflow**
- Check linker script memory definitions
- Reduce LOG_LEVEL to decrease code size

---

## Generated Output Files

| File | Description |
|------|-------------|
| `*.elf` | ELF executable (for debugging) |
| `*.bin` | Binary file (for flashing) |
| `*.hex` | Intel HEX file |
| `*.map` | Memory map file |
