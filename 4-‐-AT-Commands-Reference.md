# AT Commands Reference

This page provides the complete reference for all AT commands supported by the Argos SMD AT Kineis Firmware.

---

## Command Syntax

| Syntax | Description |
|--------|-------------|
| `AT+CMD?` | Query current value |
| `AT+CMD=?` | Query command (alternative) |
| `AT+CMD=value` | Set value |
| `AT+CMD` | Execute command |

### Response Format

- `+OK` - Command successful
- `+CMD=value` - Query response
- `+ERR:code` - Error response

---

## General Commands

### AT+VERSION

Get the AT command interface version.

```
AT+VERSION=?
```

Response: `+VERSION=x.x.x`

---

### AT+PING

Test communication with the module.

```
AT+PING=?
```

Response: `+OK`

---

### AT+FW

Get the firmware version.

```
AT+FW=?
```

Response: `+FW=x.x.x`

---

## Credentials Commands

### AT+ADDR

Get or set the device address (32-bit).

**Query:**
```
AT+ADDR=?
```
Response: `+ADDR=XXXXXXXX` (8 hex characters)

**Set:**
```
AT+ADDR=XXXXXXXX
```
Response: `+OK`

---

### AT+ID

Get or set the device ID.

**Query:**
```
AT+ID=?
```
Response: `+ID=XXXXXX`

**Set:**
```
AT+ID=XXXXXX
```
Response: `+OK`

---

### AT+SECKEY

Get or set the device secret key (16 bytes / 32 hex characters).

**Query:**
```
AT+SECKEY=?
```
Response: `+SECKEY=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX`

**Set:**
```
AT+SECKEY=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```
Response: `+OK`

⚠️ **Warning:** The secret key is stored without AES encryption in the current implementation.

---

### AT+SN

Get the device serial number.

```
AT+SN=?
```

Response: `+SN=XXXXXXXXXXXX`

---

## Radio Configuration Commands

### AT+RCONF

Get or set the radio configuration (16 bytes encrypted zone).

**Query:**
```
AT+RCONF=?
```
Response: `+RCONF=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX`

**Set:**
```
AT+RCONF=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```
Response: `+OK`

**Common Radio Configurations:**

| Modulation | Configuration |
|------------|---------------|
| LDK | `03921fb104b92859209b18abd009de96` |
| LDA2 | `2c93600d6be3bac0ccfe9047c02c058e` |
| VLDA4 | `efd2412f8570581457f2d982e76d44d7` |

⚠️ After changing radio configuration, reload the MAC profile with `AT+KMAC=1`.

---

### AT+SAVE_RCONF

Save the current radio configuration to flash memory.

```
AT+SAVE_RCONF
```

Response: `+OK`

---

## Transmission Commands

### AT+TX

Transmit data via satellite uplink.

**Syntax:**
```
AT+TX=<hex_data>
```

**Example:**
```
AT+TX=HELLO!!!
```

Response: `+OK` (transmission queued)

**Payload Size:**

| Modulation | Max Payload |
|------------|-------------|
| LDK | 16 bytes (128 bits) |
| LDA2 | Variable (4, 8, 12, 16, 20, 24 bytes) |
| VLDA4 | Variable (3 bytes) |

---

### AT+CW

Continuous Wave / Modulated Wave commands for certification testing.

**Syntax:**
```
AT+CW=<mode>,<frequency>,<power>[,<period>]
```
**Parameters:**

| Parameter | Description |
|-----------|-------------|
| `mode` | 0=OFF, 1=CW, 2=LDA2, 3=LDA2L, 4=VLDA4, 5=LDK, 6=HDA4* |
| `frequency` | Frequency in Hz (e.g., 401630000) |
| `power` | Power in dBm (e.g., 22) |
| `period` | (Optional) Delay in seconds between MW bursts |

> *Mode 6 (HDA4) only available if compiled with `USE_HDA4`

**Examples:**

AT+CW=1,401630000,22      # Start CW at 401.63 MHz, 22 dBm
AT+CW=2,401630000,27      # Start MW LDA2 at 401.63 MHz, 27 dBm
AT+CW=4,401630000,22,5    # Start MW VLDA4 with 5s between bursts
AT+CW=0,0,0               # Stop transmission



**Response:** `+OK` on success, `+ERR=<code>` on failure


⚠️ **Warning:** CW mode is for certification purposes only. Prolonged use may damage the PA.

---

## Low Power Mode Commands

### AT+LPM

Get or set the low power mode.

**Query:**
```
AT+LPM=?
```
Response: `+LPM=X`

**Set:**
```
AT+LPM=X
```

**Values:**

| Value | Mode | Current | Description |
|-------|------|---------|-------------|
| 0 (0x00) | NONE | ~3.8 mA | No low power |
| 1 (0x01) | SLEEP | ~1 mA | CPU sleep, peripherals active |
| 2 (0x02) | STOP | ~2 µA | CPU and most peripherals stopped |
| 4 (0x04) | STANDBY | ~450 nA | Deep sleep, RAM2 retained |
| 8 (0x08) | SHUTDOWN | ~30 nA | Lowest power, no retention |

⚠️ **Important:** For STANDBY and SHUTDOWN modes, the **PB3 pin must be held HIGH** to wake the module.

---

## Satellite Pass Prediction Commands

### AT+PREPASS_EN

Enable or disable the PREVIPASS satellite pass prediction algorithm.

**Query:**
```
AT+PREPASS_EN=?
```
Response: `+PREPASS_EN=X` (0=disabled, 1=enabled)

**Set:**
```
AT+PREPASS_EN=1
```
Response: `+OK`

---

### AT+UDATE

Update the UTC date and time for pass prediction.

**Query:**
```
AT+UDATE=?
```
Response: `+UDATE=YYYY-MM-DD HH:MM:SS`

**Set:**
```
AT+UDATE=YYYY-MM-DD HH:MM:SS
```
Response: `+OK`

---

## MAC Profile Commands

### AT+KMAC

Get or set the MAC profile.

**Query:**
```
AT+KMAC=?
```
Response: `+KMAC=X`

**Set:**
```
AT+KMAC=X
```

**Values:**

| Value | Profile | Description |
|-------|---------|-------------|
| 0 | BASIC | Immediate transmission, no repetition |
| 1 | BLIND | Scheduled periodic transmission with repetitions |

**BASIC Profile:**
- Sends message immediately when `AT+TX` is called
- No automatic repetitions
- Application manages QoS

**BLIND Profile:**
- Automatic periodic repetitions
- Configurable repetition count and period
- FIFO management for multiple messages

⚠️ **Important:** Since firmware v8.5.1, the MAC profile must be manually reloaded at startup using `AT+KMAC=0` then `AT+KMAC=1`.
TODO: DEFINES BLIND COMMANDS USAGE.
---

## Error Codes
Error codes are returned as `+ERR=<code>` in response to failed AT commands.

### General Kineis Stack Errors (0-999)

| Code | Name | Description |
|------|------|-------------|
| 0 | `KNS_STATUS_OK` | Success |
| 1 | `KNS_STATUS_ERROR` | Generic error |
| 2 | `KNS_STATUS_DISABLED` | Module/feature is disabled |
| 3 | `KNS_STATUS_BUSY` | Module is busy |
| 4 | `KNS_STATUS_TIMEOUT` | TX/RX timeout reached |
| 5 | `KNS_STATUS_BAD_LEN` | Data frame length error |
| 6 | `KNS_STATUS_BAD_SETTING` | Wrong settings |
| 100 | `KNS_STATUS_RF_ERR` | Transceiver error |
| 150 | `KNS_STATUS_DL_FRM_ERR` | Downlink frame error |
| 200 | `KNS_STATUS_INTERNAL_1_ERR` | Internal error #1 |
| 201 | `KNS_STATUS_INTERNAL_2_ERR` | Internal error #2 |
| 250 | `KNS_STATUS_RADIO_CONF_BAD` | Bad radio configuration |
| 251 | `KNS_STATUS_RADIO_CONF_MISSING` | Radio configuration not set |
| 252 | `KNS_STATUS_CREDENTIAL_ERROR` | Wrong credentials |
| 253 | `KNS_STATUS_KMAC_CONF_BAD` | MAC profile error |
| 300 | `KNS_STATUS_QFULL` | Queue/FIFO is full |
| 301 | `KNS_STATUS_QEMPTY` | Queue/FIFO is empty |
| 400 | `KNS_STATUS_MCU_AES_ERR` | AES wrapper error |
| 450 | `KNS_STATUS_MCU_DELAY_ERR` | Delay wrapper error |
| 500 | `KNS_STATUS_MCU_MISC_ERR` | Miscellaneous wrapper error |
| 550 | `KNS_STATUS_MCU_NVM_ERR` | NVM wrapper error |
| 600 | `KNS_STATUS_MCU_RF_ERR` | RF wrapper error |
| 650 | `KNS_STATUS_MCU_TIM_ERR` | Timer wrapper error |
| 700 | `KNS_STATUS_FLASH_ERR` | Flash error |

### Application Errors (1000+)

| Code | Name | Description |
|------|------|-------------|
| 1000 | `ERROR_UNKNOWN` | Unknown error |
| 1001 | `ERROR_INCOMPATIBLE_VALUE` | Incompatible parameter value |
| 1100 | `ERROR_INVALID_USER_DATA_LENGTH` | Invalid user data length |
| 1101 | `ERROR_DATA_QUEUE_FULL` | Data queue is full |
| 1102 | `ERROR_DATA_QUEUE_EMPTY` | Data queue is empty |
| 1200 | `ERROR_PARAMETER_FORMAT` | Wrong parameter format |
| 1201 | `ERROR_MISSING_PARAMETERS` | Missing parameters |
| 1202 | `ERROR_TOO_MANY_PARAMETERS` | Too many parameters |
| 1203 | `ERROR_UNKNOWN_AT_CMD` | Unknown AT command |
---

### Common Error Scenarios

#### "Module doesn't respond to AT commands"

| Check | Solution |
|-------|----------|
| UART connection | Verify TX/RX, baud rate 115200 8N1 |
| Power supply | Check VDD MCU = 3.3V |
| Low power mode | Hold PB3 HIGH to wake from STANDBY/SHUTDOWN |
| Firmware | Reflash firmware |

#### "TX always fails"

| Check | Solution |
|-------|----------|
| Credentials | Verify ID, ADDR, SECKEY with `AT+ID=?`, etc. |
| Radio config | Verify RCONF: `AT+RCONF=?` |
| MAC profile | Reload: `AT+KMAC=0` then `AT+KMAC=1` |
| Antenna | Connect 401 MHz antenna |
| VDD RF | Check PA power supply (1.8-5.5V) |

#### "Stack not initialized"

```
AT+KMAC=0
AT+KMAC=1
```

⚠️ **Required after every power cycle since v8.5.1**

#### "Message counter error"

The message counter (MC) must increment for each transmission. If corrupted:

1. Check RTC backup register retention
2. Verify battery/supercap for VBAT
3. Contact CLS if MC needs reset on server

#### "Radio configuration invalid"

```
AT+RCONF=03921fb104b92859209b18abd009de96   # LDK
AT+SAVE_RCONF
AT+KMAC=0
AT+KMAC=1
```

---

### Debug Log Levels

When `VERBOSE=1` is enabled during build, logs help identify errors:

| Level | Prefix | Description |
|-------|--------|-------------|
| 0 | - | No logs |
| 1 | `[ERR]` | Errors only |
| 2 | `[WRN]` | Warnings + errors |
| 3 | `[INF]` | Info + warnings + errors |
| 4 | `[DBG]` | All logs (debug) |

Enable verbose build:
```bash
make DEBUG=1 VERBOSE=1
```

---
## Command Summary Table

| Command | Read | Write | Description |
|---------|------|-------|-------------|
| AT+VERSION | ✓ | - | AT interface version |
| AT+PING | ✓ | - | Communication test |
| AT+FW | ✓ | - | Firmware version |
| AT+ADDR | ✓ | ✓ | Device address |
| AT+ID | ✓ | ✓ | Device ID |
| AT+SECKEY | ✓ | ✓ | Secret key |
| AT+SN | ✓ | - | Serial number |
| AT+RCONF | ✓ | ✓ | Radio configuration |
| AT+SAVE_RCONF | - | ✓ | Save radio config to flash |
| AT+LPM | ✓ | ✓ | Low power mode |
| AT+TX | - | ✓ | Transmit data |
| AT+CW | - | ✓ | Continuous wave mode |
| AT+PREPASS_EN | ✓ | ✓ | Pass prediction enable |
| AT+UDATE | ✓ | ✓ | UTC date/time |
| AT+KMAC | ✓ | ✓ | MAC profile |

---

## Important: Data Access Platform

⚠️ **Note:** After transmitting messages via Kineis/Argos, your data is accessible through the **Kineis Web Platform**, NOT the legacy ArgosWeb platform.

| Platform | Access | Notes |
|----------|--------|-------|
| **Kineis Portal** | https://environmental-monitoring.groupcls.com | For Kineis messages (LDA2, LDK, VLDA4) |
| **ArgosWeb** | https://argos-system.cls.fr | Does NOT list Kineis messages |

Contact CLS user office to set up your Kineis Portal account and link your device credentials.
