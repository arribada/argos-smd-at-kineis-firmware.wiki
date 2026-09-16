This page describes how to flash and debug the firmware on the Argos SMD module, including VSCode development setup.

---

## Programming Interface

The Argos SMD module is programmed via its **SWD (Serial Wire Debug)** pads (see SWD Pinout below). The module has no debug connector: each carrier board integrates its own (for example a TC2030-NL pogo-pin footprint on the Wings-SMD).

### SWD Pinout

| Signal | MCU pin | Module pad | Description |
|--------|---------|------------|-------------|
| SWDIO | PA13 | P26 | Bidirectional data |
| SWCLK | PA14 | P25 | Debug clock |
| GND | - | P6, P13-P17, P19-P21, P29 | Common ground |
| VDD | - | P31, P32 | Target voltage sense (1.8 V to 3.6 V, 3.3 V typical) |
| NRST | NRST | P35 | Hardware reset (100k pull-up on the module). Needed by `make flash-recover` |

---

## VSCode Development Setup

> **Note:** the repository does not ship a `.vscode/` folder. The files below are an example setup you create yourself. The supported way to flash is the Makefile targets (`make flash`, `make flash-app`, `make flash-recover`, see below).

### Prerequisites

1. **ARM GCC Toolchain** - via STM32CubeIDE or STM32CubeCLT
2. **J-Link Software** - from [SEGGER](https://www.segger.com/downloads/jlink/) (v8.76 or later)
3. **VSCode Extensions:**
   - **C/C++** (`ms-vscode.cpptools`) - IntelliSense and debugging
   - **Cortex-Debug** (`marus25.cortex-debug`) - ARM debugging
   - **Makefile Tools** (`ms-vscode.makefile-tools`) - Optional

### Configuration Files

The `.vscode/` folder contains:

| File | Description |
|------|-------------|
| `tasks.json` | Build and flash tasks |
| `launch.json` | Debug configurations |
| `settings.json` | Workspace settings, tool paths |
| `flash.jlink` | J-Link flash script |
| `erase.jlink` | J-Link erase script |
| `STM32WL55.svd` | Peripheral register definitions (optional) |

### Path Configuration

Update paths in `.vscode/settings.json` to match your installation:

```json
{
    "cortex-debug.gdbPath": "C:/ST/STM32CubeCLT_1.18.0/GNU-tools-for-STM32/bin/arm-none-eabi-gdb.exe",
    "cortex-debug.armToolchainPath": "C:/ST/STM32CubeCLT_1.18.0/GNU-tools-for-STM32/bin",
    "cortex-debug.JLinkGDBServerPath": "C:/Program Files/SEGGER/JLink_V876/JLinkGDBServerCL.exe",
    "terminal.integrated.env.windows": {
        "PATH": "${env:PATH};C:/ST/STM32CubeCLT_1.18.0/GNU-tools-for-STM32/bin"
    }
}
```

---

## Building with VSCode

### Default Build (Ctrl+Shift+B)

Press `Ctrl+Shift+B` to run the default build task (Debug build).

### Available Build Tasks

Access via `Ctrl+Shift+P` → "Tasks: Run Task":

| Task | Command | Description |
|------|---------|-------------|
| **Build (Debug)** | `make DEBUG=1 VERBOSE=1 -j20` | Debug build with symbols (default) |
| **Build (Release)** | `make DEBUG=0 VERBOSE=0 -j20` | Optimized release build |
| **Build (Release SPI)** | `make DEBUG=0 VERBOSE=0 COMM=SPI -j20` | Release with SPI interface |
| **Clean** | `make clean` | Remove build artifacts |
| **Rebuild (Debug)** | `make clean && make DEBUG=1 -j20` | Clean + debug build |
| **Rebuild (Release)** | `make clean && make DEBUG=0 VERBOSE=0 -j20` | Clean + release build |
| **Rebuild (Release SPI)** | `make clean && make DEBUG=0 VERBOSE=0 COMM=SPI -j20` | Clean + release SPI build |

---

## Flashing Methods

### Method 1: VSCode Tasks (Recommended)

Run via `Ctrl+Shift+P` → "Tasks: Run Task":

| Task | Description |
|------|-------------|
| **Flash (Debug)** | Build debug + flash |
| **Flash (Release)** | Build release + flash |
| **Flash (Release SPI)** | Build release SPI + flash |
| **Erase Flash with J-Link** | Full chip erase |

Each flash task automatically builds the firmware first (via `dependsOn`).

### Method 2: J-Link Commander (CLI)

**Windows:**
```bash
"C:/Program Files/SEGGER/JLink_V876/JLink.exe" -device STM32WL55JC -if SWD -speed 4000 -autoconnect 1 -CommanderScript .vscode/flash.jlink
```

**Linux/macOS:**
```bash
JLinkExe -device STM32WL55JC -if SWD -speed 4000 -autoconnect 1 -CommanderScript .vscode/flash.jlink
```

### J-Link Scripts

**flash.jlink** - Flash firmware:
```
r
h
loadfile build/argos-smd-at-kineis-firmware.hex
r
go
exit
```

**erase.jlink** - Erase chip:
```
r
h
erase
exit
```

### Method 3: STM32CubeProgrammer (GUI)

1. Download from: https://www.st.com/en/development-tools/stm32cubeprog.html
2. Connect J-Link or ST-LINK probe
3. Select connection: SWD
4. Click "Connect"
5. Go to "Erasing & Programming" tab
6. Select `build/argos-smd-at-kineis-firmware.hex`
7. Click "Start Programming"

### Method 4: STM32CubeProgrammer (CLI)

```bash
# Program app + bootloader. Do NOT use "-e all": a full erase also wipes
# FLASH_USER (0x0803B000-0x0803FFFF: ID, ADDR, SECKEY, radio conf, MC).
STM32_Programmer_CLI -c port=SWD -w build/argos-smd-at-kineis-firmware_full.bin 0x08000000 -v

# Reset and run
STM32_Programmer_CLI -c port=SWD -hardRst
```

---

## Debugging with VSCode

### Debug Configurations

Two configurations are available in `launch.json`:

| Configuration | Description |
|---------------|-------------|
| **Debug with J-Link** | Build, flash, and debug (F5) |
| **Attach with J-Link** | Attach to running target without flashing |

### Starting a Debug Session

#### Standard Debug (F5)

1. Press **F5** to start debugging
2. Firmware is built, flashed, and debugger connects
3. Execution stops at `main()`

The debug configuration includes:
- Automatic build via `preLaunchTask`
- Flash and reset via `preLaunchCommands`
- Breakpoint at `main()` via `postLaunchCommands`

#### Attach to Running Target

1. Select "Attach with J-Link" from debug dropdown
2. Press **F5**
3. Debugger attaches without resetting

### Debug Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **F5** | Start/Continue |
| **Ctrl+Shift+F5** | Restart |
| **Shift+F5** | Stop |
| **F9** | Toggle breakpoint |
| **F10** | Step Over |
| **F11** | Step Into |
| **Shift+F11** | Step Out |

### Debug Features

| Feature | Status | Notes |
|---------|--------|-------|
| Breakpoints | ✅ | Hardware breakpoints (6 available) |
| Watch expressions | ✅ | Add variables to watch |
| Call stack | ✅ | View function call hierarchy |
| Variable inspection | ✅ | Hover or use Variables panel |
| Memory viewer | ✅ | View raw memory |
| Peripheral registers | ✅ | Requires SVD file |
| Disassembly | ✅ | Right-click → Open Disassembly View |
| SWO/ITM output | No | Firmware logs go to LPUART1, not ITM. PB3 (SWO) is also the LPM wake-up pin: do not enable SWO when testing low power |

### SWO Output Configuration

The debug configuration includes SWO support for printf-style debugging:

```json
"swoConfig": {
    "enabled": true,
    "cpuFrequency": 48000000,
    "swoFrequency": 2000000,
    "source": "probe",
    "decoders": [
        {
            "type": "console",
            "label": "ITM",
            "port": 0
        }
    ]
}
```

SWO output appears in the "OUTPUT" panel under "SWO: ITM [port 0]".

> **Warning:** this firmware does not emit ITM traces (logs are on LPUART1). PB3 is shared between SWO and the WKUP3 wake-up input (module pad P23). With SWO enabled the probe drives PB3, which keeps the module out of STANDBY/SHUTDOWN or causes false wakes. Keep `swoConfig.enabled` false for any low-power test.

### SVD File for Peripheral View

For peripheral register debugging, add the STM32WL55 SVD file:

1. Download from [STM32WL55JC product page](https://www.st.com/en/microcontrollers-microprocessors/stm32wl55jc.html) (CAD Resources → CMSIS SVD)
2. Or extract from STM32CubeWL package:
   ```
   STM32Cube_FW_WL_VX.X.X/Drivers/CMSIS/Device/ST/STM32WLxx/SVD/STM32WL55xx_CM4.svd
   ```
3. Place as `.vscode/STM32WL55.svd`

The SVD file is referenced in `launch.json`:
```json
"svdFile": "${workspaceFolder}/.vscode/STM32WL55.svd"
```

---

## Debug Probes

### Supported Probes

| Probe | Interface | Speed | Notes |
|-------|-----------|-------|-------|
| **SEGGER J-Link** | SWD | 4 MHz | Recommended, best compatibility |
| **J-Link EDU Mini** | SWD | 4 MHz | Low-cost option for development |
| ST-LINK V2 | SWD | 1.8 MHz | Should work (standard SWD), not tested by Arribada |
| ST-LINK V3 | SWD | 24 MHz | Should work (standard SWD), not tested by Arribada |

### J-Link Connection Test

```bash
# Windows
"C:/Program Files/SEGGER/JLink_V876/JLink.exe" -device STM32WL55JC -if SWD -speed 4000 -autoconnect 1

# At J-Link> prompt, type:
connect
# Should show: Connected
# Type 'exit' to quit
```

---

## Flash Memory Map

| Region | Start Address | Size | Content |
|--------|---------------|------|---------|
| Application | 0x08000000 | 200 KB | Firmware code, ISR vector, app header |
| Post-mortem log | 0x08032000 | 4 KB | Crash/event log page (UW_DOPPLER `AT+PMLOG`) |
| DFU Bootloader | 0x08033000 | 32 KB | Bootloader for firmware updates |
| Flash User Data | 0x0803B000 | 20 KB | Kineis NVM, credentials, radio config (preserved) |
| **Total** | | **256 KB** | |

> **Note:** The Flash User Data region (0x0803B000-0x0803FFFF) is preserved during firmware updates. It contains Kineis credentials (ID, ADDR, SECKEY), radio configuration, and application NVM config.

> **Note:** the post-mortem log page (0x08032000) is **not** preserved: `make flash-app` and `make flash-recover` erase 0x08000000-0x08033000, `make flash-full` and `make erase` erase 0x08000000-0x0803B000, and the combined `_full.bin` image fills that page with 0xFF. Dump it with `AT+PMLOG=?` before reflashing a unit you want to analyse.

> **Known gap (v2, 1fc8e0e):** `Tools/merge_firmware.py` and the `make full` banner still describe the application region as 204 KB (0x08000000-0x08032FFF). The linker script is the reference: 200 KB of application followed by the 4 KB post-mortem log page. The merge tool only rejects applications larger than 204 KB, so the linker limit is the one that applies.

### RAM Memory Map

| Region | Start Address | Size | Content |
|--------|---------------|------|---------|
| RAM1 | 0x20000000 | 32 KB | Stack, heap, BSS |
| SRAM2 | 0x20008000 | 32 KB | Kineis context, event log, SWS baselines (retained in Standby) |
| DFU flag | 0x2000FFF8 | 8 B | DFU request flag (reserved, non-initialized) |
| **Total** | | **64 KB** | |

---

## Flashing with Make Targets

The Makefile provides dedicated targets for flashing via J-Link:

```bash
# Flash application only (erases 0x08000000-0x08033000)
make flash-app

# Flash bootloader only (erases 0x08033000-0x0803B000)
make flash-bl

# Flash combined firmware: app + bootloader (erases 0x08000000-0x0803B000)
make flash-full

# Specify J-Link serial for multiple probes
make flash-app JLINK_SERIAL=123456789
```

> **Note:** All flash targets preserve the Flash User Data region (0x0803B000+) containing Kineis credentials and radio config. The post-mortem log page (0x08032000) is erased by `flash-app`, `flash-recover`, `flash-full` and `erase`.

---

## DFU Firmware Update (via Bootloader)

The DFU bootloader allows firmware updates via UART or SPI without a debug probe.

### Entering DFU Mode

From a running application, send the AT command:
```
AT+BOOT
+BOOT=OK
```
The application jumps directly to the bootloader at 0x08033000 (no reset). This requires the bootloader to be present (image flashed with `make flash-full`); without it the command prints `+BOOT=OK` and the application keeps running. The bootloader UART baud rate is set at build time. It follows the application console (9600 for GUI/STDLN/DOPPLER UART builds, 115200 for UW_DOPPLER and SPI builds), except with `BOARD=SMD_STDALONE` where it defaults to 115200 for every application (override with `BL_UART_BAUD=`). Pass `--baudrate 115200` to `dfu_tool.py` for a 115200 bootloader (its default is 9600).

> **Known gap (v2, 1fc8e0e):** `APP=DOPPLER BOARD=SMD_STDALONE` builds an application console at 9600 but a bootloader at 115200. After `AT+BOOT`, switch the host UART to 115200, or build with `BL_UART_BAUD=9600`.

### DFU via UART

Use the Python DFU tool:

```bash
# Ping bootloader
python Tools/dfu_tool.py --port COM3 --uart --ping

# Full update: erase, write, verify, jump
python Tools/dfu_tool.py --port COM3 --uart --erase --write build/argos-smd-at-kineis-firmware_dfu.bin --verify --jump
```

### DFU Protocol (UART)

| Command | Description |
|---------|-------------|
| `AT+DFU=PING` | Check bootloader is alive, returns version |
| `AT+DFU=INFO` | Get bootloader info (version, app address, max size) |
| `AT+DFU=ERASE` | Erase application flash (102 pages) |
| `AT+DFU=WRITE,<addr>,<hex>` | Write data chunk at address |
| `AT+DFU=VERIFY,<crc32>` | Verify CRC-32 of written firmware |
| `AT+DFU=JUMP` | Jump to application (requires successful VERIFY) |
| `AT+DFU=RESET` | System reset |

### Building DFU Binary

```bash
# Build the application
make APP=GUI -j20

# Generate DFU binary
make dfu
# Output: build/argos-smd-at-kineis-firmware_dfu.bin
```

---

## Troubleshooting

### Connection Issues

**"Cannot connect to J-Link"**
- Check USB connection
- Verify J-Link LED is on (green = connected)
- Reinstall J-Link drivers
- Try different USB port

**"Cannot connect to target"**
- Verify target is powered (3.3V)
- Check SWD connections (SWDIO, SWCLK, GND)
- Reduce SWD speed: change `-speed 4000` to `-speed 1000`
- If the chip sits in STOP2/soft-off, use `make flash-recover` (NRST pulse + attach) or `make reset`
- If you must erase, use `make erase` (keeps FLASH_USER). A full chip erase also wipes ID, ADDR, SECKEY, radio configuration and MC, which then have to be re-provisioned

**"Target connection not established"**
- Target may have read protection enabled
- Run erase to clear protection (WARNING: erases all data!)

### Flash Issues

**"Timeout while preparing target, RAMCode did not respond"**

This error occurs when the chip was previously locked or in an inconsistent state.

**Solution 1:** Run erase first
```bash
"C:/Program Files/SEGGER/JLink_V876/JLink.exe" -device STM32WL55JC -if SWD -speed 4000 -autoconnect 1 -CommanderScript .vscode/erase.jlink
```

**Solution 2:** Power cycle the target
1. Disconnect power
2. Wait 5 seconds
3. Reconnect power
4. Try flashing again

**Solution 3:** Reduce speed and add delay

Modify `flash.jlink`:
```
r
h
sleep 100
erase
sleep 100
loadfile build/argos-smd-at-kineis-firmware.hex
r
go
exit
```

### Debug Issues

**"Debugger doesn't stop at main()"**
- The debug configuration includes `break main` in `postLaunchCommands`
- If it still doesn't stop, use **Ctrl+Shift+F5** to restart
- Verify `DEBUG=1` was used in build

**"Source file not found"**
- Rebuild with `DEBUG=1` for debug symbols
- Check `executable` path in `launch.json`

**"Cannot read memory"**
- Target may be in low power mode
- Add breakpoint before LPM entry
- Use "Attach" instead of "Launch" for running targets

### Read Protection (RDP)

If the chip has Read-Out Protection enabled:

```bash
# STM32WL55: regress RDP level 1 -> 0 with STM32CubeProgrammer
STM32_Programmer_CLI -c port=SWD mode=UR -ob RDP=0xAA
```

> **Warning:** Unlocking RDP erases all flash contents!

---

## Target Hardware Specifications

| Parameter | Value |
|-----------|-------|
| MCU | STM32WL55JC |
| Core | ARM Cortex-M4 @ 48 MHz |
| Flash | 256 KB @ 0x08000000 |
| RAM | 64 KB @ 0x20000000 |
| Debug Interface | SWD |
| Operating Voltage | 1.8V - 3.6V (typ. 3.3V) |

---

## Quick Reference

| Action | VSCode | Terminal |
|--------|--------|----------|
| Build Debug | `Ctrl+Shift+B` | `make DEBUG=1 VERBOSE=1 -j20` |
| Build Release | Task: "Build (Release)" | `make DEBUG=0 VERBOSE=0 -j20` |
| Flash Debug | Task: "Flash (Debug)" | J-Link script |
| Flash Release | Task: "Flash (Release)" | J-Link script |
| Erase Chip | Task: "Erase Flash with J-Link" | J-Link script |
| Debug | `F5` | - |
| Stop Debug | `Shift+F5` | - |
| Restart Debug | `Ctrl+Shift+F5` | - |
| Step Over | `F10` | - |
| Step Into | `F11` | - |

---

## Next Steps

- [[AT Commands Reference|4-‐-AT-Commands-Reference]] - Test the firmware
- [[Firmware Architecture|5-‐-Firmware-Architecture]] - Understand the code
- [[Development Guide|6-‐-Development-guide]] - Modify and extend

## Quick reference — make targets (v3.6.0+)

`make help` prints the full list. Essentials:

| Target | Effect |
|---|---|
| `make flash` | full image (app + bootloader), erases `0x08000000-0x0803B000`, **FLASH_USER preserved** |
| `make flash-app` | app only, bootloader kept |
| `make flash-recover` | **NRST-pulse attach** (r0/r1) + app flash — the only reliable path when the chip is in STOP2/soft-off and plain SWD attach fails ("Failed to initialize DAP") |
| `make reset` | NRST pulse only — wakes a deaf board without reflashing |
| `make erase` | wipe app+bootloader, credentials/NVM preserved |
| `make erase-all` | full chip erase **including ID/ADDR/SECKEY/RCONF/NVM/MC** — dangerous |

Bench rules learned the hard way:
- `make clean` is MANDATORY when changing any build flag (`DEBUG`, `BOARD`, `APP`, `REED_*`): make does not track flag changes and silently links stale objects.
- Unplug the J-Link probe for any reed/gesture/power-off test — SWO (PB3) is tied to the reed node on the SMD_STDALONE bench wiring.
- Production builds (`DEBUG=0`) tear the UART down ~2 s after boot: console re-entry is the 3 s magnet gesture (CONFIG mode), not a terminal retry.
