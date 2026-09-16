This guide explains how to modify and extend the Argos SMD AT Kineis Firmware for new developers.

---

## Getting Started

### Prerequisites

1. **Toolchain**: ARM GCC (arm-none-eabi-gcc)
   - Included in STM32CubeCLT or STM32CubeIDE
   - Path: `C:/ST/STM32CubeCLT_1.18.0/GNU-tools-for-STM32/bin`

2. **Build Tools**: Make (GNU Make or compatible)
   - Included in MSYS2 or STM32CubeCLT

3. **Debugger**: J-Link or ST-Link with SWD interface

4. **IDE (Optional)**: VSCode with Cortex-Debug extension

### Building Your First Firmware

```bash
# Clone and enter the repository
cd argos-smd-at-kineis-firmware

# Build Debug version (GUI mode, UART interface, SMD_PA board)
make DEBUG=1 -j20

# Build Release version (SPI interface)
make DEBUG=0 COMM=SPI -j20

# Build DOPPLER tracker for SMD_OP
make APP=DOPPLER BOARD=SMD_OP LPM=SHUTDOWN -j20

# Build UW_DOPPLER underwater tracker
make APP=UW_DOPPLER BOARD=SMD_STDALONE -j20

# Build combined firmware (app + bootloader)
make full

# Clean build artifacts
make clean
```

---

## Code Organization

### Where to Find Things

| What you want to do | Where to look |
|---------------------|---------------|
| Add a new AT command | `Kineis/App/Managers/MGR_AT_CMD/Src/` |
| Add a new SPI command | `Kineis/App/Managers/MGR_SPI_CMD/Src/` |
| Modify PA control | `Kineis/Extdep/Mcu/Src/mcu_misc.c` |
| Change NVM/Flash handling | `Kineis/Extdep/Mcu/Src/mcu_nvm.c` |
| Modify low power behavior | `Kineis/Lpm/Src/lpm.c` |
| Change GPIO configuration | `Core/Src/gpio.c` |
| Add new error codes | `Kineis/Extdep/Conf/kineis_sw_conf.h` |
| Add a new board BSP | `Core/Inc/bsp/bsp_smd_*.h` |
| Modify DOPPLER behavior | `Kineis/App/kns_app_doppler.c` |
| Modify UW_DOPPLER behavior | `Kineis/App/kns_app_uw_doppler.c` |
| Modify linker sections | `STM32WL55XX_FLASH_APP.ld` |
| Change build options | `Makefile` |

---

## Adding a New AT Command

### Step 1: Declare the Command Handler

In `Kineis/App/Managers/MGR_AT_CMD/Inc/mgr_at_cmd_list_general.h` (or appropriate header), add:

```c
/**
 * @brief Handler for AT+MYCOMMAND command
 * @param pu8_cmdParamString Raw command string
 * @param e_exec_mode ATCMD_STATUS_MODE (=?) or ATCMD_ACTION_MODE (=<params>, or bare AT+CMD)
 * @return true on success, false on error
 */
bool bMGR_AT_CMD_MYCOMMAND_cmd(uint8_t *pu8_cmdParamString, enum atcmd_type_t e_exec_mode);
```

### Step 2: Implement the Command Handler

In `Kineis/App/Managers/MGR_AT_CMD/Src/mgr_at_cmd_list_general.c`:

```c
bool bMGR_AT_CMD_MYCOMMAND_cmd(uint8_t *pu8_cmdParamString, enum atcmd_type_t e_exec_mode)
{
    // Handle status mode (AT+MYCOMMAND=?)
    if (e_exec_mode == ATCMD_STATUS_MODE) {
        // Return current value
        MCU_AT_CONSOLE_send("+MYCOMMAND=%d\r\n", some_value);
        return bMGR_AT_CMD_logSucceedMsg();  // Sends +OK
    }

    // Handle action mode (AT+MYCOMMAND=value)
    if (e_exec_mode == ATCMD_ACTION_MODE) {
        int16_t param;
        int16_t scan_res = sscanf((const char *)pu8_cmdParamString,
                                  "AT+MYCOMMAND=%hd", &param);

        if (scan_res != 1) {
            return bMGR_AT_CMD_logFailedMsg(ERROR_PARAMETER_FORMAT);
        }

        // Validate parameter
        if (param < 0 || param > 100) {
            return bMGR_AT_CMD_logFailedMsg(ERROR_INCOMPATIBLE_VALUE);
        }

        // Apply the setting
        some_value = param;

        return bMGR_AT_CMD_logSucceedMsg();
    }

    return bMGR_AT_CMD_logFailedMsg(ERROR_UNKNOWN_AT_CMD);
}
```

### Step 3: Add Index to Enum

In `Kineis/App/Managers/MGR_AT_CMD/Inc/mgr_at_cmd_list.h`, add your command index to the `atcmd_idx_t` enum **before** `ATCMD_MAX_COUNT`:

```c
enum atcmd_idx_t {
    // ... existing commands ...
    AT_MYCOMMAND,     /**< My new command */
    ATCMD_MAX_COUNT,  // This auto-increments
    ATCMD_UNKNOWN_COMMAND = ATCMD_MAX_COUNT
};
```

> **Note:** `ATCMD_MAX_COUNT` is the last value in an enum, not a `#define`. Adding entries before it automatically updates the count.

### Step 4: Register in Command Table

In `Kineis/App/Managers/MGR_AT_CMD/Src/mgr_at_cmd_list.c`:

```c
const struct atcmd_desc_t cas_atcmd_list_array[ATCMD_MAX_COUNT] = {
    // ... existing commands ...

    { "AT+MYCOMMAND", 12, bMGR_AT_CMD_MYCOMMAND_cmd},  // 12 = strlen("AT+MYCOMMAND")
};

// Update atcmd_version when adding or removing commands
const char *atcmd_version = "v1.0.0";
```

> **Note:** the dispatcher selects the **longest** matching command name, so table order does not matter for prefixes (e.g. `AT+SWS` vs `AT+SWSCFG`). Keeping longer names first is still a readable convention.

---

## Adding a New SPI Command

SPI commands follow a similar pattern but use binary protocol.

### Step 1: Define Command ID

In `Kineis/App/Managers/MGR_SPI_CMD/Inc/mgr_spi_cmd_list.h`:

```c
typedef enum {
    CMD_NONE = 0,
    // ... existing commands ...
    CMD_MYCOMMAND = 0x41,  // Next free ID after CMD_READ_TX_HDLR (0x40); 0x30-0x3F reserved for DFU. Raise SPICMD_MAX_COUNT to 0x42
    SPICMD_MAX_COUNT
} CmdValue;
```

### Step 2: Implement Handler

In the appropriate source file:

```c
bool bMGR_SPI_CMD_MYCOMMAND(SPI_Buffer *rx, SPI_Buffer *tx)
{
    // Parse parameters from rx->data[1..n]
    uint8_t param = rx->data[1];

    // Process command
    // ...

    // Prepare response in tx->data
    tx->data[0] = 0x00;  // Status OK
    tx->data[1] = result;
    tx->next_req = 2;    // Response length

    // Start TX
    MCU_SPI_DRIVER_writeread();
    return true;
}
```

### Step 3: Register in Command Table

In `mgr_spi_cmd_list.c`, add to `cas_spicmd_list_array[]`.

---

## Modifying MCU Wrappers

### Adding a New Hardware Feature

1. **Create wrapper header** in `Kineis/Extdep/Mcu/Inc/`:

```c
// mcu_myfeature.h
#ifndef MCU_MYFEATURE_H
#define MCU_MYFEATURE_H

#include "kns_types.h"

enum KNS_status_t MCU_MYFEATURE_init(void);
enum KNS_status_t MCU_MYFEATURE_read(uint8_t *data);
enum KNS_status_t MCU_MYFEATURE_write(uint8_t value);

#endif
```

2. **Implement in** `Kineis/Extdep/Mcu/Src/`:

```c
// mcu_myfeature.c
#include "mcu_myfeature.h"
#include "main.h"  // For HAL and pin definitions
#include "mgr_log.h"

enum KNS_status_t MCU_MYFEATURE_init(void)
{
    // Initialize hardware
    return KNS_STATUS_OK;
}

// ... other functions
```

3. **Add to Makefile**:

```makefile
C_SOURCES += $(KINEIS_DIR)/Extdep/Mcu/Src/mcu_myfeature.c
```

---

## Working with the Kineis Stack

### Important: Library Constraints

The Kineis stack (`libkineis.a`) is pre-compiled. You **cannot** modify:
- Frame encoding/decoding algorithms
- MAC layer internals
- L1 protocol handling

You **can**:
- Implement MCU wrappers (the stack calls your code)
- Handle events from the stack
- Configure the stack via `KNS_CFG_*` functions

### Sending Data to Satellites

```c
#include "kns_mac.h"
#include "kns_q.h"

void send_message(uint8_t *data, uint16_t bitlen)
{
    struct KNS_MAC_appEvt_t appEvt = {
        .id = KNS_MAC_SEND_DATA,
        .data_ctxt = {
            .usrdata = {0},
            .usrdata_bitlen = bitlen,
            .sf = KNS_SF_NO_SERVICE,  // Service flag
        }
    };

    // Copy data
    memcpy(appEvt.data_ctxt.usrdata, data, (bitlen + 7) / 8);

    // Push to queue
    enum KNS_status_t status = KNS_Q_push(KNS_Q_DL_APP2MAC, (void *)&appEvt);
    if (status != KNS_STATUS_OK) {
        // Handle error
    }
}
```

### Processing Stack Events

```c
enum KNS_status_t process_mac_events(void)
{
    struct KNS_MAC_srvcEvt_t srvcEvt;
    enum KNS_status_t status = KNS_Q_pop(KNS_Q_UL_MAC2APP, (void *)&srvcEvt);

    if (status != KNS_STATUS_OK)
        return status;

    switch (srvcEvt.id) {
    case KNS_MAC_TX_DONE:
        // Transmission successful
        break;
    case KNS_MAC_TX_TIMEOUT:
        // Transmission timed out
        break;
    case KNS_MAC_ERROR:
        // Handle error
        break;
    default:
        break;
    }

    return KNS_STATUS_OK;
}
```

---

## Power Amplifier Modifications

### Changing PA Timing

In `Kineis/Extdep/Mcu/Inc/mcu_misc.h`:

```c
// Increase boot delay if PA needs more stabilization time
#define MCU_PA_BOOTDELAY_MS  250  // Current default (v2); a further 200 ms TCXO stabilisation delay follows
```

### Adding PA Diagnostics

```c
// In mcu_misc.c
bool MCU_MISC_is_pa_enabled(void)
{
#if BSP_HAS_EXTERNAL_PA
    return (HAL_GPIO_ReadPin(PA_PSU_EN_GPIO_Port, PA_PSU_EN_Pin) == GPIO_PIN_SET);
#else
    return false;  // No external PA on LP variant
#endif
}
```

---

## Low Power Mode Customization

### Modifying Wake Sources

In `Kineis/Lpm/Src/lpm.c`, modify the `LPM_enter_*` functions:

```c
void LPM_enter_standby(void)
{
    // Configure wake-up pins
    HAL_PWR_EnableWakeUpPin(PWR_WAKEUP_PIN3);  // PB3

    // Clear wake-up flags
    __HAL_PWR_CLEAR_FLAG(PWR_FLAG_WUF);

    // Enter standby
    HAL_PWR_EnterSTANDBYMode();
}
```

### Adding Pre-Sleep Callbacks

```c
// Register a callback to be called before entering low power
typedef void (*lpm_callback_t)(void);
static lpm_callback_t pre_sleep_cb = NULL;

void LPM_register_pre_sleep(lpm_callback_t cb)
{
    pre_sleep_cb = cb;
}

static void LPM_prepare_sleep(void)
{
    if (pre_sleep_cb != NULL) {
        pre_sleep_cb();
    }
    // ... existing pre-sleep code
}
```

---

## Debugging Tips

### Enable Debug Output

In Makefile, set:
```makefile
DEBUG=1
VERBOSE=1
```

Or use the `MGR_LOG_*` macros in your code:

```c
#include "mgr_log.h"

void my_function(void)
{
    MGR_LOG_DEBUG("Entering %s\r\n", __func__);
    MGR_LOG_VERBOSE("Parameter value: %d\r\n", value);

    // For hex data
    for (int i = 0; i < len; i++)
        MGR_LOG_DEBUG_RAW("%02X", data[i]);
    MGR_LOG_DEBUG_RAW("\r\n");
}
```

### Using J-Link RTT

For real-time debugging without UART overhead, configure RTT in your debugger.

### Common Debug Scenarios

| Issue | What to check |
|-------|---------------|
| AT commands not responding | UART configuration, `MGR_AT_CMD_start()` called |
| TX fails immediately | Radio config, PA enable, TCXO warmup |
| Wake from standby fails | Wake pin configuration, RTC settings |
| SPI communication errors | SPI mode/polarity, clock speed, NSS timing |

---

## Build Configurations

### Makefile Variables Reference

| Variable | Values | Default | Description |
|----------|--------|---------|-------------|
| `DEBUG` | 0, 1 | 1 | Debug build with symbols |
| `VERBOSE` | 0, 1 | 1 | Enable verbose logging |
| `COMM` | UART, SPI | UART | Communication interface |
| `APP` | GUI, STDLN, UW_DOPPLER, DOPPLER | GUI | Application mode |
| `BOARD` | SMD_PA, SMD_NOPA, SMD_STDALONE, SMD_OP | SMD_PA | Hardware board variant |
| `MAC_PRFL` | BASIC, BLIND | BASIC | MAC profile |
| `LPM` | NONE, SLEEP, STOP, STANDBY, SHUTDOWN | SHUTDOWN | Deepest low power mode compiled in (boot default of the allowed bitmap) |

### Example Build Commands

```bash
# Full debug build for development
make DEBUG=1 VERBOSE=1 COMM=UART -j20

# Production GUI build (app + bootloader)
make DEBUG=0 VERBOSE=0 COMM=UART MAC_PRFL=BASIC -j20 full

# DOPPLER tracker for SMD_OP deployment
make DEBUG=0 VERBOSE=0 APP=DOPPLER BOARD=SMD_OP LPM=SHUTDOWN -j20

# UW_DOPPLER underwater tracker (do not add REED_WKUP3_WIRE=1 for potted units,
# see Building the Project)
make BOARD=SMD_STDALONE APP=UW_DOPPLER COMM=UART VERBOSE=0 DEBUG=0 MAC_PRFL=BASIC -j20 full

# Build combined app + bootloader: pass the same flags as the app build
make APP=GUI COMM=UART -j20 full
```

---

## Testing Your Changes

### Unit Testing AT Commands

Use a serial terminal (Tera Term, PuTTY) at 9600 baud:

```
AT+PING=?
+OK

AT+VERSION=?
+VERSION=v1.0.0
+OK

AT+MYCOMMAND=42
+OK

AT+MYCOMMAND=?
+MYCOMMAND=42
+OK
```

### Testing SPI Interface

Use a logic analyzer or SPI master (Arduino, Raspberry Pi) to verify:
1. Command reception
2. Response format
3. Timing constraints

### RF Testing

Use `AT+CW` command for continuous wave testing:

```
# Start CW at 401.63 MHz, 22 dBm
AT+CW=1,401630000,22
+OK

# Measure with spectrum analyzer

# Stop
AT+CW=0,0,0
+OK
```

---

## Version Control Best Practices

### Commit Message Format

```
<type>: <short description>

<detailed description if needed>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code restructuring
- `docs`: Documentation
- `build`: Build system changes

### Before Committing

1. Build both Debug and Release
2. Test basic AT commands
3. Check for compiler warnings
4. Update version if adding commands

---

## Common Pitfalls

### 1. Forgetting to Update ATCMD_MAX_COUNT

**Symptom**: New command not found or crashes

**Fix**: Increment `ATCMD_MAX_COUNT` in header

### 2. Wrong String Length in Command Registration

**Symptom**: Command partially matches or doesn't parse

**Fix**: Verify the length matches `strlen("AT+COMMAND")`

### 3. ISR-Unsafe Code in Callbacks

**Symptom**: Random crashes, watchdog resets

**Fix**: Don't use `HAL_Delay()` in ISR context, use `DELAY_MS()` macro or defer work

### 4. Flash Write Without Erase

**Symptom**: NVM data corrupted

**Fix**: Always erase flash page before writing

### 5. Stack Overflow

**Symptom**: Hard fault, random behavior

**Fix**: Check stack usage, reduce local arrays, use static buffers

---

## Getting Help

- Check existing command implementations for patterns
- Review the Kineis stack headers (`kns_mac.h`, `kns_cfg.h`, etc.)
- Enable verbose logging to trace execution flow
- Use debugger to step through stack interactions