# 3 - Programming the Module

This page describes how to flash and debug the firmware on the Argos SMD module, including VSCode development setup.

---

## Programming Interface

The Argos SMD module is programmed via **SWD (Serial Wire Debug)** interface using a TC2030-NL pogo-pin connector.

### SWD Pinout

| Pin | Function |
|-----|----------|
| SWDIO | Data I/O |
| SWCLK | Clock |
| GND | Ground |
| VDD | Target voltage sense (3.3V) |
| NRST | Reset (optional) |

---

## VSCode Development Setup

The repository includes a complete `.vscode/` configuration for building, flashing, and debugging.

### Prerequisites

1. **ARM GCC Toolchain** - via STM32CubeCLT or standalone
2. **J-Link Software** - from [SEGGER](https://www.segger.com/downloads/jlink/)
3. **VSCode Extensions:**
   - **C/C++** (`ms-vscode.cpptools`)
   - **Cortex-Debug** (`marus25.cortex-debug`)
   - **Makefile Tools** (`ms-vscode.makefile-tools`) - optional

### Configuration Files

| File | Description |
|------|-------------|
| `tasks.json` | Build and flash tasks |
| `launch.json` | Debug configurations |
| `c_cpp_properties.json` | IntelliSense settings |
| `settings.json` | Workspace settings, tool paths |
| `flash.jlink` | J-Link flash script |
| `erase.jlink` | J-Link erase script |

### Path Configuration

Update paths in `.vscode/settings.json` to match your installation:

```json
{
    "cortex-debug.gdbPath": "C:/ST/STM32CubeCLT_1.18.0/GNU-tools-for-STM32/bin/arm-none-eabi-gdb.exe",
    "cortex-debug.armToolchainPath": "C:/ST/STM32CubeCLT_1.18.0/GNU-tools-for-STM32/bin",
    "cortex-debug.JLinkGDBServerPath": "C:/Program Files/SEGGER/JLink_V876/JLinkGDBServerCL.exe"
}
```

---

## Building

### VSCode (Recommended)

Press `Ctrl+Shift+B` for default build, or use Task menu:

| Task | Description |
|------|-------------|
| **Build (Debug)** | Debug build with symbols (`DEBUG=1`) |
| **Build (Release)** | Optimized release build |
| **Build (Release SPI)** | Release with SPI communication |
| **Clean** | Remove build artifacts |
| **Rebuild (Debug)** | Clean + build |

### Terminal

```bash
make DEBUG=1 -j20      # Debug build (parallel)
make DEBUG=0 -j20      # Release build
make COMM=SPI -j20     # SPI communication mode
make clean             # Clean build
```

---

## Flashing Methods

### Method 1: VSCode Tasks (Recommended)

Run task via `Ctrl+Shift+P` → "Tasks: Run Task":

| Task | Description |
|------|-------------|
| **Flash (Debug)** | Build debug + flash |
| **Flash (Release)** | Build release + flash |
| **Flash (Release SPI)** | Build release SPI + flash |
| **Erase Flash with J-Link** | Full chip erase |

### Method 2: J-Link Commander (CLI)

```bash
# Windows
"C:/Program Files/SEGGER/JLink_V876/JLink.exe" -device STM32WL55JC -if SWD -speed 4000 -autoconnect 1 -CommanderScript .vscode/flash.jlink

# Linux/macOS
JLinkExe -device STM32WL55JC -if SWD -speed 4000 -autoconnect 1 -CommanderScript .vscode/flash.jlink
```

**flash.jlink script:**
```
r
h
loadfile build/argos-smd-at-kineis-firmware.hex
r
go
exit
```

### Method 3: nRF Command Line Tools (nrfjprog)

Nordic's nrfjprog works with any J-Link probe for programming ARM Cortex-M devices:

```bash
# Erase and program
nrfjprog --family NRF52 --program build/argos-smd-at-kineis-firmware.hex --chiperase --verify

# Program without erase (faster)
nrfjprog --family NRF52 --program build/argos-smd-at-kineis-firmware.hex --sectorerase --verify

# Reset and run
nrfjprog --reset
```

> **Note:** Use `--family NRF52` for generic Cortex-M4 targets like STM32WL55.

### Method 4: STM32CubeProgrammer (GUI)

1. Download from: https://www.st.com/en/development-tools/stm32cubeprog.html
2. Connect debug probe (ST-LINK or J-Link)
3. Select connection: ST-LINK or SWD
4. Click "Connect"
5. Go to "Erasing & Programming" tab
6. Select the `.bin` or `.hex` file
7. Set Start Address: `0x08000000`
8. Click "Start Programming"

### Method 5: STM32CubeProgrammer (CLI)

```bash
# Connect and erase
STM32_Programmer_CLI -c port=SWD -e all

# Program binary
STM32_Programmer_CLI -c port=SWD -w build/argos-smd-at-kineis-firmware.bin 0x08000000 -v

# Reset and run
STM32_Programmer_CLI -c port=SWD -hardRst
```

---

## Debugging

### Quick Start (2 Steps)

1. **Press F5** - Starts debug session (builds, flashes, connects)
2. **Press Ctrl+Shift+F5** - Restart → Stops at `main()`

> **Why 2 steps?** The STM32WL55 may start from ROM on first launch. Manual restart ensures clean start from your firmware.

### Debug Configurations

| Configuration | Description |
|---------------|-------------|
| **Debug with J-Link** | Build, flash, and debug (F5) |
| **Attach with J-Link** | Attach to running target |
| **Flash and Debug** | Flash with reset and debug |

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **F5** | Start/Continue debug |
| **Ctrl+Shift+F5** | Restart (stops at main) |
| **Shift+F5** | Stop debugging |
| **F9** | Toggle breakpoint |
| **F10** | Step Over |
| **F11** | Step Into |
| **Shift+F11** | Step Out |

### Debug Features

- ✅ Breakpoints
- ✅ Watch expressions
- ✅ Call stack
- ✅ Variable inspection
- ✅ Memory viewer
- ✅ Peripheral registers (with SVD file)
- ✅ Disassembly view
- ✅ SWO/ITM printf output

### SVD File for Peripheral View

For peripheral register debugging, download the STM32WL55 SVD file:

1. Go to [STM32WL55JC product page](https://www.st.com/en/microcontrollers-microprocessors/stm32wl55jc.html)
2. Download "CMSIS SVD" under CAD Resources
3. Place as `.vscode/STM32WL55.svd`

Or extract from STM32CubeWL package:
```
STM32Cube_FW_WL_VX.X.X/Drivers/CMSIS/Device/ST/STM32WLxx/SVD/STM32WL55.svd
```

---

## Debug Probes

### Supported Probes

| Probe | Interface | Notes |
|-------|-----------|-------|
| **SEGGER J-Link** | SWD | Recommended, fast |
| ST-LINK V2/V3 | SWD | Built into Nucleo boards |
| Black Magic Probe | SWD | Open source |

### J-Link Connection Test

```bash
# Quick test
"C:/Program Files/SEGGER/JLink_V876/JLink.exe" -device STM32WL55JC -if SWD -speed 4000 -autoconnect 1

# Should connect and show J-Link Commander prompt
# Type 'exit' to quit
```

---

## Flash Memory Map

| Region | Address | Size | Content |
|--------|---------|------|---------|
| Application | 0x08000000 | ~224 KB | Firmware code |
| Configuration | 0x08038000 | 32 KB | User config (credentials, radio) |

---

## Troubleshooting

### Build Issues

**"arm-none-eabi-gcc: command not found"**
- Check ARM toolchain is installed
- Update `compilerPath` in `c_cpp_properties.json`
- Restart VSCode

### Connection Issues

**"Cannot connect to J-Link"**
- Check USB connection
- Verify J-Link LED is on
- Try reducing SWD speed: `4000` → `1000`

**"Cannot connect to target"**
- Verify target is powered (3.3V)
- Check SWD connections (SWDIO, SWCLK, GND)
- Try chip erase: "Erase Flash with J-Link" task
- Check NRST pin

**Debugger doesn't stop at main()**
- Use **Ctrl+Shift+F5** after F5
- Verify `DEBUG=1` in build

### Read Protection

If the chip has Read-Out Protection (RDP) enabled:

```bash
# With STM32CubeProgrammer - WARNING: erases all flash!
STM32_Programmer_CLI -c port=SWD -ob RDP=0xAA
```

---

## Target Hardware

| Parameter | Value |
|-----------|-------|
| MCU | STM32WL55JC (Cortex-M4) |
| Flash | 256 KB @ 0x08000000 |
| RAM | 64 KB @ 0x20000000 |
| Interface | SWD |
| Debugger | J-Link (recommended) |

---

## Quick Reference

| Action | VSCode | Terminal |
|--------|--------|----------|
| Build Debug | `Ctrl+Shift+B` | `make DEBUG=1 -j20` |
| Build Release | Task menu | `make DEBUG=0 -j20` |
| Flash | Task: "Flash (Debug)" | J-Link script |
| Debug | `F5` | - |
| Stop Debug | `Shift+F5` | - |
| Restart | `Ctrl+Shift+F5` | - |

---

## Additional Resources

- [J-Link Documentation](https://www.segger.com/products/debug-probes/j-link/)
- [Cortex-Debug Extension](https://marketplace.visualstudio.com/items?itemName=marus25.cortex-debug)
- [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html)
- [nRF Command Line Tools](https://www.nordicsemi.com/Products/Development-tools/nRF-Command-Line-Tools)
