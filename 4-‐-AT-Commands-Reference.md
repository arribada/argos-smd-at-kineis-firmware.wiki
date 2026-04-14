This page provides a complete reference for all AT commands supported by the Kineis firmware.

## Overview

The firmware implements an AT command interface (version **v0.7**) for communication over UART (9600 baud, 8N1) or SPI.

The available commands depend on the application mode (`APP`):
- **General commands** are available in all modes (GUI, STDLN, DOPPLER, UW_DOPPLER)
- **DOPPLER commands** are only available with `APP=DOPPLER`
- **UW_DOPPLER commands** are only available with `APP=UW_DOPPLER`

### Command Format

```
AT+COMMAND[=parameter1,parameter2,...]<CR><LF>
```

### Response Format

| Response | Description |
|----------|-------------|
| `+OK` | Command executed successfully |
| `+ERROR=<code>` | Error occurred (see [Error Codes](#error-codes)) |
| `+<CMD>=<value>` | Response with data |

---

## General Commands

### AT+PING

Tests communication with the module.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+PING?` | `+OK` |

**Example:**
```
AT+PING?
+OK
```

---

### AT+VERSION

Returns the AT command interface version.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+VERSION=?` | `+VERSION=<version>` |

**Example:**
```
AT+VERSION=?
+VERSION=v0.7
+OK
```

---

### AT+FW

Returns the firmware version (git commit ID).

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+FW?` | `+FW=<commit_id>` |

**Example:**
```
AT+FW?
+FW=d725755
+OK
```

---

### AT+ID

Gets or sets the device ID (decimal format).

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+ID?` | `+ID=<decimal_id>` |
| Action | `AT+ID=<decimal_id>` | `+OK` or `+ERROR=<code>` |

**Parameters:**
- `decimal_id`: Device ID as decimal number (max 7 digits, up to 28-bit value)

**Note:** The ID is stored in little-endian format in memory.

**Example:**
```
AT+ID?
+ID=1234567
+OK

AT+ID=9876543
+OK
```

---

### AT+ADDR

Gets or sets the device address (4 bytes hexadecimal).

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+ADDR?` | `+ADDR=<8_hex_chars>` |
| Action | `AT+ADDR=<7-8_hex_chars>` | `+OK` or `+ERROR=<code>` |

**Parameters:**
- `hex_address`: Device address as 7 or 8 hexadecimal characters (28 or 32 bits)

**Example:**
```
AT+ADDR?
+ADDR=01234567
+OK

AT+ADDR=AABBCCDD
+OK
```

---

### AT+SECKEY

Gets or sets the device security key (AES-128, 16 bytes).

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+SECKEY?` | `+SECKEY=<32_hex_chars>` |
| Action | `AT+SECKEY=<32_hex_chars>` | `+OK` or `+ERROR=<code>` |

**Parameters:**
- `hex_key`: 128-bit security key as 32 hexadecimal characters

**Example:**
```
AT+SECKEY?
+SECKEY=00112233445566778899aabbccddeeff
+OK

AT+SECKEY=AABBCCDDEEFF00112233445566778899
+OK
```

---

### AT+SN

Returns the device serial number (read-only).

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+SN?` | `+SN=<serial_number>` |

**Example:**
```
AT+SN?
+SN=KIM2345678
+OK
```

---

### AT+MC

Gets or sets the Message Counter value.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+MC?` | `+MC=<value>` |
| Action | `AT+MC=<value>` | `+OK` or `+ERROR=<code>` |

**Parameters:**
- `value`: Message counter value (16-bit unsigned integer)

**Example:**
```
AT+MC?
+MC=42
+OK

AT+MC=100
+OK
```

---

### AT+TCXO_WU

Gets or sets the TCXO warmup time in milliseconds.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+TCXO_WU?` | `+TCXO=<ms>` |
| Action | `AT+TCXO_WU=<ms>` | `+OK` or `+ERROR=<code>` |

**Parameters:**
- `ms`: TCXO warmup time in milliseconds (0-30000)

**Example:**
```
AT+TCXO_WU?
+TCXO=100
+OK

AT+TCXO_WU=150
+OK
```

---

## Configuration Commands

### AT+RCONF

Gets or sets the radio configuration.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+RCONF?` | `+RCONF=<min_freq>,<max_freq>,<rf_level>,<modulation>` |
| Action | `AT+RCONF=<16_bytes_hex>` | `+OK` or `+ERROR=<code>` |

**Status Response Parameters:**
- `min_freq`: Minimum frequency in Hz
- `max_freq`: Maximum frequency in Hz
- `rf_level`: RF power level in dBm
- `modulation`: Modulation type (LDA2, LDA2L, VLDA4, HDA4, LDK)

**Action Parameters:**
- `16_bytes_hex`: 128-bit (32 hex characters) raw radio configuration

**Example:**
```
AT+RCONF?
+RCONF=401620000,401680000,22,LDA2
+OK
```

---

### AT+SAVE_RCONF

Saves the current radio configuration to non-volatile memory.

| Mode | Syntax | Response |
|------|--------|----------|
| Action | `AT+SAVE_RCONF` | `+OK` or `+ERROR=<code>` |

**Example:**
```
AT+SAVE_RCONF
+OK
```

---

### AT+LPM

Gets or sets the allowed Low Power Modes bitmap.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+LPM?` | `+LPM=0x<hex_bitmap>` |
| Action | `AT+LPM=0x<hex_bitmap>` | `+OK` or `+ERROR=<code>` |

**Bitmap Values:**
| Bit | Value | Mode |
|-----|-------|------|
| 0 | 0x01 | NONE (no low power) |
| 1 | 0x02 | SLEEP |
| 2 | 0x04 | STOP |
| 3 | 0x08 | STANDBY |
| 4 | 0x10 | SHUTDOWN |

**Example:**
```
AT+LPM?
+LPM=0x1F
+OK

AT+LPM=0x04
+OK
```

---

## Transmission Commands

### AT+TX

Transmits user data to the Argos satellite network.

| Mode | Syntax | Response |
|------|--------|----------|
| Action | `AT+TX=<hex_data>[,0x<attr>]` | `+OK` then `+TX=<status>,<data>` |

**Parameters:**
- `hex_data`: User payload in hexadecimal (max 24 bytes for LDA2/VLD protocols, up to 632 bytes for HDA4)
- `attr` (optional): Service flag attribute (default 0x00)

**Asynchronous Responses:**
| Response | Description |
|----------|-------------|
| `+TX=0,<data>` | Transmission successful |
| `+TX=<error>,<data>` | Transmission failed (4=timeout, 100=RF error) |
| `+TXACK=0` | Acknowledgment transmitted successfully |
| `+TXACK=<error>` | Acknowledgment failed |

**Example:**
```
AT+TX=AABBCCDD
+OK
+TX=0,AABBCCDD
```

---

### AT+RX (Conditional)

Starts or stops RX mode. **Only available when compiled with `USE_RX_STACK`.**

| Mode | Syntax | Response |
|------|--------|----------|
| Action | `AT+RX=0` | Stop RX, `+OK` or `+ERROR=<code>` |
| Action | `AT+RX=1` | Start RX, `+OK` or `+ERROR=<code>` |

**Asynchronous Responses (when RX enabled):**
| Response | Description |
|----------|-------------|
| `+RX=<data>,<rssi>` | Data received with RSSI value |
| `+DL=<data>` | Downlink message received |
| `+SATDET=<duration>,<freq>,<rssi>` | Satellite detected |
| `+SATLOST=` | Satellite signal lost |
| `+SATDET=0,0,0` | Satellite detection timeout |

**Example:**
```
AT+RX=1
+OK

AT+RX=0
+OK
```

---

## MAC Commands

### AT+KMAC

Gets or sets the MAC profile configuration.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+KMAC?` | `+KMAC=<profile_id>,<config_hex>` |
| Action | `AT+KMAC=<profile_id>[,<config_hex>]` | `+OK` or `+ERROR=<code>` |

**Profile IDs:**
| ID | Profile | Description |
|----|---------|-------------|
| 0 | NONE | No profile |
| 1 | BASIC | Immediate transmission |
| 2 | BLIND | Scheduled transmission with retransmissions |

**Config (for BLIND profile):**
- 6 bytes hexadecimal configuration data

**Example:**
```
AT+KMAC?
+KMAC=1,000000000000
+OK

AT+KMAC=2,0A14001E0000
+OK
```

---

### AT+UDATE

Sets the current date/time in the modem (stub - always returns OK).

| Mode | Syntax | Response |
|------|--------|----------|
| Action | `AT+UDATE=<datetime>` | `+OK` |

---

## Test/Certification Commands

### AT+CW

Starts or stops Continuous Wave (CW) or modulated wave transmission for testing.

| Mode | Syntax | Response |
|------|--------|----------|
| Action | `AT+CW=<mode>,<freq>,<power>[,<period>]` | `+OK` or `+ERROR=<code>` |

**Parameters:**
- `mode`: Transmission mode (hex value)
- `freq`: Center frequency in Hz
- `power`: RF power level in dBm
- `period` (optional): Delay between retransmissions in seconds (0 = continuous)

**Mode Values:**
| Mode | Description |
|------|-------------|
| 0x00 | Stop transmission |
| 0x01 | Continuous Wave (unmodulated carrier) |
| 0x02 | LDA2 modulated wave |
| 0x03 | LDA2L modulated wave |
| 0x04 | VLDA4 modulated wave |
| 0x05 | LDK modulated wave |
| 0x06 | HDA4 modulated wave (if enabled) |

**Example:**
```
# Start CW at 401.63 MHz, 22 dBm
AT+CW=1,401630000,22
+OK

# Start LDA2 modulated transmission
AT+CW=2,401630000,22
+OK

# Start LDA2 with 5 second delay between bursts
AT+CW=2,401630000,22,5
+OK

# Stop transmission
AT+CW=0,0,0
+OK
```

---

## Error Codes

### Kineis Stack Status Codes (0-999)

| Code | Name | Description |
|------|------|-------------|
| 0 | KNS_STATUS_OK | Operation successful |
| 1 | KNS_STATUS_ERROR | Generic error |
| 2 | KNS_STATUS_DISABLED | Module/feature disabled |
| 3 | KNS_STATUS_BUSY | Module is busy |
| 4 | KNS_STATUS_TIMEOUT | Timeout reached |
| 5 | KNS_STATUS_BAD_LEN | Data frame length error |
| 6 | KNS_STATUS_BAD_SETTING | Wrong settings |
| 100 | KNS_STATUS_RF_ERR | RF transceiver error |
| 150 | KNS_STATUS_DL_FRM_ERR | Downlink frame error |
| 200 | KNS_STATUS_INTERNAL_1_ERR | Internal error #1 |
| 201 | KNS_STATUS_INTERNAL_2_ERR | Internal error #2 |
| 250 | KNS_STATUS_RADIO_CONF_BAD | Radio configuration is wrong |
| 251 | KNS_STATUS_RADIO_CONF_MISSING | Radio configuration not set |
| 252 | KNS_STATUS_CREDENTIAL_ERROR | Credentials are wrong |
| 253 | KNS_STATUS_KMAC_CONF_BAD | MAC profile configuration error |
| 300 | KNS_STATUS_QFULL | Queue/FIFO is full |
| 301 | KNS_STATUS_QEMPTY | Queue/FIFO is empty |
| 400 | KNS_STATUS_MCU_AES_ERR | AES wrapper error |
| 450 | KNS_STATUS_MCU_DELAY_ERR | Delay wrapper error |
| 500 | KNS_STATUS_MCU_MISC_ERR | Miscellaneous wrapper error |
| 550 | KNS_STATUS_MCU_NVM_ERR | NVM wrapper error |
| 600 | KNS_STATUS_MCU_RF_ERR | RF wrapper error |
| 650 | KNS_STATUS_MCU_TIM_ERR | Timer wrapper error |
| 700 | KNS_STATUS_FLASH_ERR | Flash memory error |

### Application Error Codes (1000+)

| Code | Name | Description |
|------|------|-------------|
| 1000 | ERROR_UNKNOWN | Unknown error |
| 1001 | ERROR_INCOMPATIBLE_VALUE | Incompatible parameter value |
| 1100 | ERROR_INVALID_USER_DATA_LENGTH | User data length invalid |
| 1101 | ERROR_DATA_QUEUE_FULL | Data queue is full |
| 1102 | ERROR_DATA_QUEUE_EMPTY | Data queue is empty |
| 1200 | ERROR_PARAMETER_FORMAT | Parameter format error |
| 1201 | ERROR_MISSING_PARAMETERS | Required parameters missing |
| 1202 | ERROR_TOO_MANY_PARAMETERS | Too many parameters provided |
| 1203 | ERROR_UNKNOWN_AT_CMD | Unknown AT command |

---

## Command Summary Table

### General Commands (all modes)

| Command | Status (?) | Action (=) | Description |
|---------|:----------:|:----------:|-------------|
| AT+PING | Yes | No | Test communication |
| AT+VERSION | Yes | No | Get AT command version and list |
| AT+FW | Yes | No | Get firmware version |
| AT+ID | Yes | Yes | Get/Set device ID |
| AT+ADDR | Yes | Yes | Get/Set device address |
| AT+SECKEY | Yes | Yes | Get/Set security key |
| AT+SN | Yes | No | Get serial number |
| AT+MC | Yes | Yes | Get/Set message counter |
| AT+TCXO_WU | Yes | Yes | Get/Set TCXO warmup time |
| AT+RCONF | Yes | Yes | Get/Set radio configuration |
| AT+RCONFRAW | Yes | No | Get raw radio config bytes |
| AT+SAVE_RCONF | No | Yes | Save radio config to NVM |
| AT+LPM | Yes | Yes | Get/Set low power mode |
| AT+TX | No | Yes | Transmit data |
| AT+RX | No | Yes | Start/Stop RX mode* |
| AT+CW | No | Yes | Continuous/modulated wave |
| AT+UDATE | No | Yes | Set date/time |
| AT+KMAC | Yes | Yes | Get/Set MAC profile |
| AT+BOOT | No | Yes | Enter DFU bootloader mode |

*Only available with `USE_RX_STACK` enabled.

### DOPPLER Commands (`APP=DOPPLER`)

| Command | Status (?) | Action (=) | Description |
|---------|:----------:|:----------:|-------------|
| AT+DPLCFG | Yes | Yes | Get/Set DOPPLER config |
| AT+DPLWKU | Yes | Yes | Get/Reset WKU boot counter |
| AT+DEPLOY | Yes | Yes | Get/Set deploy mode |
| AT+SAVE | No | Yes | Save config to NVM |
| AT+LOG | Yes | Yes | Dump/Clear event log |
| AT+LED | Yes | Yes | Get/Set LED mode (SMD_STDALONE) |
| AT+BATCFG | Yes | Yes | Get/Set battery threshold (SMD_STDALONE) |

### UW_DOPPLER Commands (`APP=UW_DOPPLER`)

| Command | Status (?) | Action (=) | Description |
|---------|:----------:|:----------:|-------------|
| AT+SWS | Yes | Yes | Get SWS status / Enable-disable |
| AT+SWSCFG | Yes | Yes | Get/Set SWS config |
| AT+SWSFORCE | Yes | No | Force SWS measurement |
| AT+TXCFG | Yes | Yes | Get/Set TX scheduling config |
| AT+DEPLOY | Yes | Yes | Get/Set deploy mode |
| AT+SAVE | No | Yes | Save config to NVM |
| AT+LOG | Yes | Yes | Dump/Clear event log |
| AT+LED | Yes | Yes | Get/Set LED mode (SMD_STDALONE) |
| AT+BATCFG | Yes | Yes | Get/Set battery threshold (SMD_STDALONE) |

---

## System Commands

### AT+BOOT

Enters DFU bootloader mode for firmware updates. The device resets and starts the bootloader at 0x08033000.

| Mode | Syntax | Response |
|------|--------|----------|
| Action | `AT+BOOT` | `+OK` (then device resets to bootloader) |

**Example:**
```
AT+BOOT
+OK
```

After this command, the device enters DFU mode. Use the DFU tool or AT+DFU commands to update firmware.

---

### AT+RCONFRAW

Returns the raw radio configuration bytes from flash.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+RCONFRAW=?` | `+RCONFRAW=<32_hex_chars>` |

**Example:**
```
AT+RCONFRAW=?
+RCONFRAW=03921fb104b92859209b18abd009de96
+OK
```

---

## DOPPLER Application Commands

These commands are only available when built with `APP=DOPPLER`.

### AT+DPLCFG

Gets or sets the DOPPLER transmission configuration.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+DPLCFG=?` | `+DPLCFG=<msg_count>,<msg_interval_s>,<seq_interval_s>,<tpl_interval_s>` |
| Action | `AT+DPLCFG=<msg_count>,<msg_interval_s>,<seq_interval_s>,<tpl_interval_s>` | `+OK` or `+ERROR` |

**Parameters:**
| Parameter | Type | Range | Default | Description |
|-----------|------|-------|---------|-------------|
| `msg_count` | uint8 | 1-255 | 3 | Messages per sequence |
| `msg_interval_s` | uint32 | 1-4294967 | 60 | Seconds between messages |
| `seq_interval_s` | uint32 | 1-131072 | 14400 | Seconds between sequences (max 36h for RTC mode) |
| `tpl_interval_s` | uint32 | 0+ | 0 | TPL5111 timer period (0 = not used) |

**Example:**
```
AT+DPLCFG=?
+DPLCFG=3,60,14400,0
+OK

AT+DPLCFG=5,30,7200,0
+OK
```

---

### AT+DPLWKU

Reads or resets the WKU (wake-up) boot counter stored in flash.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+DPLWKU=?` | `+DPLWKU=<hi>,<lo>` (64-bit counter split into two 32-bit values) |
| Action | `AT+DPLWKU=0` | `+OK` (resets counter) |

**Example:**
```
AT+DPLWKU=?
+DPLWKU=0,1234
+OK
```

---

### AT+DEPLOY (DOPPLER)

Gets or sets the deploy mode. When deployed, UART is disabled after a 5-second boot window to save power.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+DEPLOY=?` | `+DEPLOY=<0\|1>` |
| Action | `AT+DEPLOY=<0\|1>` | `+OK` |

| Value | Description |
|-------|-------------|
| `0` | Config mode: UART always active |
| `1` | Deployed: UART disabled after 5s boot window (unless AT command received) |

**Usage:**
```
AT+DEPLOY=1
+OK
AT+SAVE
+OK
```

After reboot, the device will listen on UART for 5 seconds. If no AT command is received, UART is fully de-initialized. Send any AT command (e.g. `AT+PING`) during the 5s window to keep UART active for reconfiguration.

---

### AT+SAVE (DOPPLER)

Saves current DOPPLER configuration to NVM flash with CRC32 integrity.

| Mode | Syntax | Response |
|------|--------|----------|
| Action | `AT+SAVE` | `+OK` or `+ERROR` |

---

### AT+LOG (DOPPLER)

Dumps or clears the event log (stored in SRAM2, survives warm resets).

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+LOG=?` | Dumps all events then `+OK` |
| Action | `AT+LOG` | Clears log, `+OK` |

**Event format:** `#NNN t=TICK e=TYPE s=STATE d=DATA`

---

### AT+LED (DOPPLER)

Gets or sets LED mode (SMD_STDALONE only).

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+LED=?` | `+LED=<0\|1\|2>` |
| Action | `AT+LED=<0\|1\|2>` | `+OK` |

| Value | Description |
|-------|-------------|
| `0` | LED always off |
| `1` | LED enabled |
| `2` | LED enabled for 24h then auto-off |

---

### AT+BATCFG (DOPPLER)

Gets or sets battery protection threshold (SMD_STDALONE only).

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+BATCFG=?` | `+BATCFG=<min_mV>,<cur_mV>` |
| Action | `AT+BATCFG=<min_mV>` | `+OK` |

---

## UW_DOPPLER Application Commands

These commands are only available when built with `APP=UW_DOPPLER`.

### AT+SWS

Gets SWS (Salt Water Switch) status or enables/disables SWS.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+SWS=?` | `+SWS=<state>,<adc>,<air_bl>,<water_bl>,<threshold>,<enabled>` |
| Action | `AT+SWS=<0\|1>` | `+OK` |

| Field | Description |
|-------|-------------|
| `state` | 0=unknown, 1=surface, 2=underwater |
| `adc` | Last raw ADC reading (0-4095) |
| `air_bl` | Current air baseline |
| `water_bl` | Current water baseline |
| `threshold` | Detection threshold |
| `enabled` | 1=enabled, 0=disabled |

---

### AT+SWSCFG

Gets or sets SWS configuration parameters.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+SWSCFG=?` | `+SWSCFG=<thr_min>,<thr_max>,<air_init>,<water_init>,<interval_ms>,<max_dive_s>,<min_surf_s>` |
| Action | `AT+SWSCFG=<thr_min>,<thr_max>,<air_init>,<water_init>,<interval_ms>,<max_dive_s>,<min_surf_s>` | `+OK` |

**Validation:** `thr_min < thr_max`, `water_init > air_init`, `interval_ms > 0`

---

### AT+SWSFORCE

Forces an immediate SWS measurement and returns the result.

| Mode | Syntax | Response |
|------|--------|----------|
| Action | `AT+SWSFORCE` | `+SWS=<state>,<adc>` then `+OK` |

---

### AT+TXCFG

Gets or sets the TX scheduling configuration.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+TXCFG=?` | `+TXCFG=<interval_s>,<growth%>,<max_interval_s>,<max_count>` |
| Action | `AT+TXCFG=<interval_s>,<growth%>,<max_interval_s>,<max_count>` | `+OK` |

**TX Interval Formula:** `T(n) = T_initial * (1 + growth/100)^n`

| Parameter | Type | Range | Default | Description |
|-----------|------|-------|---------|-------------|
| `interval_s` | uint16 | 1-65535 | 10 | Initial TX interval (seconds) |
| `growth%` | uint8 | 0-255 | 10 | Interval growth percentage |
| `max_interval_s` | uint16 | 1-65535 | 600 | Maximum interval cap |
| `max_count` | uint8 | 0-255 | 0 | Max TX per surface (0=unlimited) |

---

### AT+DEPLOY (UW_DOPPLER)

Gets or sets deploy mode. Same behavior as DOPPLER deploy mode.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+DEPLOY=?` | `+DEPLOY=<0\|1>` |
| Action | `AT+DEPLOY=<0\|1>` | `+OK` |

| Value | Description |
|-------|-------------|
| `0` | Config mode: SWS runs but no satellite TX, UART always active |
| `1` | Deployed: TX enabled, UART disabled after 5s boot window |

---

### AT+SAVE (UW_DOPPLER)

Saves all configuration (TX, SWS, deploy, LED, battery) to NVM flash.

---

### AT+LOG (UW_DOPPLER)

Dumps or clears the event log. Same format as DOPPLER AT+LOG.

---

### AT+LED, AT+BATCFG (UW_DOPPLER)

Same as DOPPLER versions. Available on SMD_STDALONE only.

---

## Parameter Persistence (Flash vs RAM)

Not all parameters survive a power cycle. The table below shows where each parameter is stored:

### Persisted in Flash (survive power cycle)

| Parameter | Command | Storage | Notes |
|-----------|---------|---------|-------|
| Device ID | `AT+ID` | Flash user data | One-time setup, provided by CLS |
| Device Address | `AT+ADDR` | Flash user data | One-time setup, provided by CLS |
| Security Key | `AT+SECKEY` | Flash user data | One-time setup, provided by CLS |
| Radio Config | `AT+RCONF` + `AT+SAVE_RCONF` | Flash user data | Must call `SAVE_RCONF` to persist |
| Message Counter | `AT+MC` | Flash user data | Auto-incremented by stack after each TX |
| DOPPLER config | `AT+DPLCFG` + `AT+SAVE` | Flash NVM (CRC32) | msg_count, intervals, etc. |
| UW_DOPPLER config | `AT+TXCFG`/`AT+SWSCFG` + `AT+SAVE` | Flash NVM (CRC32) | TX scheduling, SWS config |
| Deploy mode | `AT+DEPLOY` + `AT+SAVE` | Flash NVM (CRC32) | 0=config, 1=deployed |
| LED mode | `AT+LED` + `AT+SAVE` | Flash NVM (CRC32) | DOPPLER/UW_DOPPLER only |
| WKU boot counter | auto | Flash (wear-leveled) | DOPPLER MCU_DONE mode only |

### RAM only (lost on power cycle / reset)

| Parameter | Command | Default | Notes |
|-----------|---------|---------|-------|
| **TCXO warmup** | `AT+TCXO_WU` / SPI `WRITE_TCXO_WU` | **2000ms** | Must re-send after each boot to change |
| **LPM bitmap** | `AT+LPM` / SPI `WRITE_LPM` | Compile-time (`LPM=` flag) | Must re-send after each boot to change |
| **MAC profile** | `AT+KMAC` | Compile-time (`MAC_PRFL=` flag) | Auto-loaded at boot from compile default |
| Event log | `AT+LOG` | Empty | In SRAM2, survives warm resets but lost on power cycle |
| SWS baselines | auto | From NVM or defaults | In SRAM2 retention, survives warm resets |

### Implications for Host Integration

**One-time setup** (after first flash):
```
AT+ID=<id>
AT+ADDR=<addr>
AT+SECKEY=<key>
AT+RCONF=<rconf>
AT+SAVE_RCONF
```
These persist forever. No need to re-send after power cycle.

**Every boot** (if non-default values needed):
```
AT+TCXO_WU=100       ← only if you want faster than 2000ms default
AT+LPM=0x04          ← only if you want STOP mode instead of compile default
```

**No action needed at boot:**
- Radio config: already in flash from `SAVE_RCONF`
- MAC profile: auto-loaded from compile-time default
- Credentials (ID, ADDR, SECKEY): already in flash

---

## BLIND MAC Profile Usage

When using the BLIND MAC profile (`AT+KMAC=2,...`), transmissions are scheduled according to the profile configuration. The configuration bytes define:

1. **Tr (Repetition Period)**: Time between transmission attempts
2. **Number of retransmissions**: How many times to repeat the message
3. **Timing parameters**: Various timing constraints

For detailed BLIND profile configuration, refer to the Kineis documentation.