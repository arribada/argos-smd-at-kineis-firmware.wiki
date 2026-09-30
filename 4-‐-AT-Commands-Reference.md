This page provides a complete reference for all AT commands supported by the Kineis firmware.

## Overview

The firmware implements an AT command interface (version **v1.0.0**) for communication over UART or SPI. (v1.0.0 adds the TX frame handler appended to `+TX` responses and, over SPI, `CMD_READ_TX_HDLR` 0x40 + BLIND profile config via `WRITE_KMAC` — all backward-compatible.)

**Firmware version:** this page documents the **v2** firmware. On the `main` branch (AT version v0.6) only VERSION, PING, FW, ADDR, ID, SECKEY, SN, RCONF, SAVE_RCONF, LPM (single argument), MC, TCXO_WU, TX, RX, CW, UDATE and KMAC exist; AT+RCONFRAW, AT+BOOT, AT+KCFG, AT+KEVT, AT+DL, AT+GNSS, AT+PREPASS_EN, the 2-argument `AT+LPM` and all DOPPLER/UW_DOPPLER commands are v2 only.

**Interface:** LPUART1, PA2 = TX (module pad P5), PA3 = RX (module pad P4), 8N1. **Baud rate:** 9600 for GUI, STDLN and DOPPLER UART builds; 115200 for `APP=UW_DOPPLER` (HSI clock, survives STOP2 cycling) and for `COMM=SPI` builds (LPUART1 is then a log console).

**Query syntax:** status queries are always `AT+CMD=?`. The form `AT+CMD?` is not recognised and returns `+ERROR=1203`.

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
| Status | `AT+PING=?` | `+OK` |

**Example:**
```
AT+PING=?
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
+VERSION=v1.0.0
+OK
```

---

### AT+FW

Returns the firmware version (git commit ID).

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+FW=?` | `+FW=<commit_id>[*]_<build flags>,<lib versions>,<build date>` |

**Example:**
```
AT+FW=?
+FW=1fc8e0e_Shtdwn_gui_basic_Pa_Uart,libkineis_...,libknsrf_wl_...,Sep 16 2026_10:00:00
+OK
```

---

### AT+ID

Gets or sets the device ID (decimal format).

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+ID=?` | `+ID=<decimal_id>` |
| Action | `AT+ID=<decimal_id>` | `+OK` or `+ERROR=<code>` |

**Parameters:**
- `decimal_id`: Device ID as decimal number, 1 to 7 digits (max 9999999). Written to flash immediately.

**Note:** The ID is stored in little-endian format in memory.

**Example:**
```
AT+ID=?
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
| Status | `AT+ADDR=?` | `+ADDR=<8_hex_chars>` (lowercase) |
| Action | `AT+ADDR=<7-8_hex_chars>` | `+OK` or `+ERROR=<code>` |

**Parameters:**
- `hex_address`: Device address as 7 or 8 hexadecimal characters (28 or 32 bits)

**Example:**
```
AT+ADDR=?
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
| Status | `AT+SECKEY=?` | `+SECKEY=<32_hex_chars>` (lowercase) |
| Action | `AT+SECKEY=<32_hex_chars>` | `+OK` or `+ERROR=<code>` |

**Parameters:**
- `hex_key`: 128-bit security key as 32 hexadecimal characters

**Example:**
```
AT+SECKEY=?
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
| Status | `AT+SN=?` | `+SN=<serial_number>` |

**Example:**
```
AT+SN=?
+SN=KIM2345678
+OK
```

---

### AT+MC

Gets or sets the Message Counter value.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+MC=?` | `+MC=<value>` |
| Action | `AT+MC=<value>` | `+OK` or `+ERROR=<code>` |

**Parameters:**
- `value`: Message counter, 0 to 511 (9-bit protocol field). Larger values (up to 65535) are folded modulo 512. Stored in flash.

**Example:**
```
AT+MC=?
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
| Status | `AT+TCXO_WU=?` | `+TCXO=<ms>` (default 2000, not saved in flash) |
| Action | `AT+TCXO_WU=<ms>` | `+OK` or `+ERROR=<code>` |

**Parameters:**
- `ms`: TCXO warmup time in milliseconds (0-30000)

**Example:**
```
AT+TCXO_WU=?
+TCXO=2000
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
| Status | `AT+RCONF=?` | `+RCONF=<min_freq>,<max_freq>,<rf_level>,<modulation>` then `+OK` (or `+ERROR=1001` if the RF level is not compatible with the board PA) |
| Action | `AT+RCONF=<32_hex_chars>` | `+OK` or `+ERROR=<code>`. Written to flash immediately. Send `AT+KMAC=1` (or your profile) afterwards to reload the MAC with the new configuration. |

**Status Response Parameters:**
- `min_freq`: Minimum frequency in Hz
- `max_freq`: Maximum frequency in Hz
- `rf_level`: RF power level in dBm
- `modulation`: Modulation type (LDA2, LDA2L, VLDA4, HDA4, LDK)

**Action Parameters:**
- `16_bytes_hex`: 128-bit (32 hex characters) raw radio configuration

**Example:**
```
AT+RCONF=?
+RCONF=401620000,401680000,22,LDA2
+OK
```

---

### AT+SAVE_RCONF

Kept for compatibility with KIM modules, where a separate save step is required. On the SMD module this command does nothing and always returns `+OK`: `AT+RCONF=<hex>` already writes the radio configuration to flash.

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

Gets or sets the allowed Low Power Modes bitmap, and optionally forces a specific
mode. See **[[Low Power Modes|8-‐-Low-Power-Modes]]** for measured current and the
STANDBY vs SHUTDOWN difference.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+LPM=?` | `+LPM=0x<bitmap>` or `+LPM=0x<bitmap>,0x<forced>` (hex without leading zero, e.g. `+LPM=0xF,0x4`) |
| Action (set bitmap) | `AT+LPM=0x<bitmap>` | `+OK` or `+ERROR=<code>` |
| Action (force mode) | `AT+LPM=0x<bitmap>,0x<forced>` | `+OK` or `+ERROR=<code>` |

**Mode values (bitmap, not sequential):**
| Value | Mode |
|-------|------|
| 0x00 | NONE (no low power) |
| 0x01 | SLEEP |
| 0x02 | STOP |
| 0x04 | STANDBY |
| 0x08 | SHUTDOWN |

> STANDBY is `0x04`, SHUTDOWN is `0x08`. **Hex only** — `AT+LPM=4` (decimal) is
> rejected with `+ERROR=1200`. The 2-argument form forces a mode (`forced=0x00`
> clears it); needed because the MAC otherwise keeps the module in STANDBY at rest.

**Example:**
```
AT+LPM=?
+LPM=0xF
+OK

AT+LPM=0x0F,0x04     ← force STANDBY (v2 only)
+OK

AT+LPM=?
+LPM=0xF,0x4
+OK
```

---

## Transmission Commands

### AT+TX

Transmits user data to the Argos satellite network.

| Mode | Syntax | Response |
|------|--------|----------|
| Action | `AT+TX=<hex_data>[,0x<attr>]` | `+OK` then `+TX=<status>,<data>,<hdlr>` |

**Parameters:**
- `hex_data`: User payload in hexadecimal. The maximum depends on the modulation in the radio configuration: LDA2 and LDA2L 24 bytes, LDK 16 bytes, VLDA4 3 bytes (HDA4 builds: longer frames). Shorter payloads are zero-padded to the next valid size (LDA2: 4, 8, 12, 16, 20 or 24 bytes) and the `+TX=` result echoes the padded data. Too long returns `+ERROR=1100`.
- Timing: the module waits for the TCXO warm-up (`AT+TCXO_WU`, default 2000 ms) before replying `+OK`.
- `attr` (optional): message attribute byte, **1 byte = exactly 2 hex digits, mandatory `0x` prefix** (parse pattern `0x%hX`). Range `0x00`-`0xFF`; omitted ⇒ `0x00` (plain one-way uplink, no service requested). It sets the Argos **service flag** for the frame, telling the MAC/network what kind of exchange this message expects (simple uplink, mail request, acknowledged uplink…). See **[Attribute byte layout](#attribute-byte-layout)** below.

#### Attribute byte layout

The attribute is a bitfield packed into 1 byte:

| Bits | Field | Meaning |
|------|-------|---------|
| 0-2 | **service flag** (`sf`) | Requested Argos service, see table below |
| 3 | `backFront` | Insertion order in the TX FIFO: `0` = back (default), `1` = front |
| 4-7 | reserved | Keep 0 |

**Service flag values (bits 0-2):**

| `attr` value | Service flag | Meaning |
|--------------|--------------|---------|
| `0x00` | NONE | Plain one-way uplink, no service (default) |
| `0x01` | MAIL_REQUEST | Uplink that also polls for a pending downlink / mail |
| `0x02` | UNICAST_ACK | Reserved — internal use (ACK of a unicast beacon cmd) |
| `0x03` | MULTICAST_ACK | Reserved — internal use (ACK of a multicast beacon cmd) |
| `0x04` | PACK | Acknowledged uplink: request a downlink ACK from the network |
| `0x05` | PACK_EMERGENCY | Acknowledged uplink flagged as emergency |

> Values `0x02` and `0x03` are reserved for the stack's own beacon-ACK handling; a host should use `0x00`, `0x01`, `0x04` or `0x05`. Requesting an ACK service (`0x01/0x04/0x05`) requires an RX-capable build and MAC profile, otherwise the TX completes as a plain uplink.
>
> **⚠️ Uplink-only builds:** every service flag except `0x00` needs a **downlink** (an ACK or a mail beacon coming back from the network) to be meaningful. The default SMD firmware is **uplink-only** (`USE_RX_STACK=0`, build tag `Tx`, no `AT+RX`), so `0x01`, `0x04` and `0x05` have no usable effect — the frame is still transmitted, but no ACK/mail can be received or processed. On a standard SMD build, **only `attr=0x00` (the default) is useful**; specify `attr` only if you run an RX-enabled build (tag `Trx`).

**Asynchronous Responses:**
| Response | Description |
|----------|-------------|
| `+TX=0,<data>,<hdlr>` | Transmission successful |
| `+TX=<error>,<data>,<hdlr>` | Transmission failed (4=timeout, 100=RF error) |
| `+TXACK=0` | Acknowledgment transmitted successfully |
| `+TXACK=<error>` | Acknowledgment failed |

- `<hdlr>`: signed 16-bit Kineis TX **frame handler** (decimal), **appended at the END** of the line. `-1` if none. It identifies the frame in the stack's TX FIFO and lets a host correlate an async result to the message it submitted.

> **Backward-compatibility note — differs from the Kineis KIM reference.** This firmware appends the handler **last** and keeps the accept reply as `+OK` (there is **no** `+HDLR=` line). `<status>` and `<data>` keep their original positions, so a host parsing only the first two fields is unaffected. The KIM / `krd_fw` reference instead puts the handler **first** (`+HDLR=<hdlr>` on accept, then `+TX=<hdlr>,<status>,<data>`) — **not** wire-compatible with this firmware. Over SPI the same handler is read via the separate command `CMD_READ_TX_HDLR` (0x40).

**Example:**
```
AT+TX=AABBCCDD
+OK
+TX=0,AABBCCDD,5

AT+TX=AABBCCDD,0x04     ← same payload, request a downlink ACK (PACK service)
+OK
+TX=0,AABBCCDD,6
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
| Status | `AT+KMAC=?` | `+KMAC=<profile_id>,<14_hex_chars>` (no `+OK` line follows). UW_DOPPLER: fixed `+KMAC=1,0000000000` then `+OK` |
| Action | `AT+KMAC=<profile_id>[,<config_hex>]` | `+OK` (sent when the MAC has accepted the profile) or `+ERROR=<code>` |

**Profile IDs:**
| ID | Profile | Description |
|----|---------|-------------|
| 0 | NONE | No profile |
| 1 | BASIC | Immediate transmission |
| 2 | BLIND | Scheduled transmission with retransmissions |

**Config (for BLIND profile):** 7 bytes (14 hex characters), packed little-endian:

| Byte(s) | Field | Type |
|---------|-------|------|
| 0 | `retx_nb` (at least 1) | int8 |
| 1 | `nb_parrallel_msg` (default 1, do not exceed 4) | uint8 |
| 2-5 | `retx_period_s` (seconds, 60 to 65535, little-endian) | uint32 |
| 6 | `per_offset` | int8 |

A legacy 12-character context is accepted (`per_offset` = 0). UW_DOPPLER builds accept only profile 0 or 1.

**Example:**
```
AT+KMAC=?
+KMAC=1,00000000000000

AT+KMAC=2,04013C00000000     ← BLIND, retx_nb 4, 1 message, 60 s period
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
| 7 | KNS_STATUS_ABORT | Operation aborted (e.g. FIFO flush) |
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
| 1002 | ERROR_FEATURE_NOT_AVAILABLE | Feature not available in this build/board (AT+DL, AT+GNSS, AT+KCFG write, SHUTDOWN on a build without `LPM=SHUTDOWN`) |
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
| AT+KCFG | Yes | No | v11.1.0: read MAC config bitmap (write refused with `+ERROR=1002`) |
| AT+KEVT | Yes | No | v11.1.0: dump pending MAC events |
| AT+DL | No | Yes | v11.1.0: Argos downlink RX (FEATURE_NOT_AVAILABLE on boards without RX HW) |
| AT+GNSS | Yes | No | v11.1.0: GNSS position (FEATURE_NOT_AVAILABLE without GNSS HW) |
| AT+PREPASS_EN | No | Yes | Prepass stub (GUI compatibility) |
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
| AT+SWS | Yes | Yes | SWS status / enable-disable |
| AT+SWSCFG | Yes | Yes | SWS config (10 fields, incl. surface lockout) |
| AT+SWSFORCE | Yes | Yes | Force SWS measurement |
| AT+TXCFG | Yes | Yes | TX scheduling (7 fields: interval/growth/max/count/jitter/cooldown/seq_restart) |
| AT+DEPLOY | Yes | Yes | Deploy mode (0=config, 1=deployed) |
| AT+SAVE | Yes | Yes | Save config to NVM (CRC32) |
| AT+LOG | Yes | Yes | Dump / clear event log (SRAM2) |
| AT+LED | Yes | Yes | LED mode |
| AT+BATCFG | Yes | Yes | Min TX battery voltage |
| AT+RATECFG | Yes | Yes | Rate limiter window/max (default 20 TX per 3600 s) |
| AT+RATE | Yes | No | Rate limiter live state (blocked, retry_in) |
| AT+RATECLEAR | No | Yes | Wipe the rate limiter ring |
| AT+STATUS | Yes | No | 15-field runtime snapshot |
| AT+DIAG | No | Yes | Self-test (SWS/BAT/REED + LED colour cycle) |
| AT+MODE | Yes | Yes | OPERATIONAL / CONFIG / POWER_OFF |
| AT+LOGLVL | Yes | Yes | Log threshold (0=TRACE..4=NONE) |
| AT+UARTLOG | Yes | Yes | Gate spontaneous logs |
| AT+PAYCFG | Yes | Yes | Payload format (0=legacy, 1=minimal F.6 24-bit) + stats window |
| AT+STATS | Yes | No | Avg underwater/surface episode durations |
| AT+LPMSTAT | Yes | No | STOP2 telemetry (uptime/slept/count/duty) |
| AT+LPMTHR | Yes | Yes | LPM scheduler thresholds |
| AT+DUTYCFG | Yes | Yes | Legacy duty-cycle config |
| AT+LBCFG | Yes | Yes | Low-battery mode config |
| AT+LB | Yes | No | Low-battery live state |
| AT+TXSTATS | Yes | Yes | TX counters (clear via action) |
| AT+PMLOG | Yes | Yes | Post-mortem flash log (dump / clear) |
| AT+TEST | No | Yes | Forced TX burst (1-10) |
| AT+RESET | No | Yes | Software reset |
| AT+SHUTDOWN | No | Yes | Power off (0=magnet wake, N=RTC wake) |
| AT+STOPTEST | No | Yes | STOP2 validation (1-60 s) |
| AT+STANDBYTEST | No | Yes | Legacy STANDBY diagnostic (broken on SMD_STDALONE) |

---

## System Commands

### AT+BOOT

Enters DFU bootloader mode for firmware updates. The application jumps directly (no reset) to the bootloader at 0x08033000. The bootloader must have been flashed (full image); otherwise the application keeps running.

| Mode | Syntax | Response |
|------|--------|----------|
| Action | `AT+BOOT` (also `AT+BOOT=` or `AT+BOOT=?`) | `+BOOT=OK`, then the bootloader takes over the UART (baud rate: see [[Programming the Module|3-‐-Programming-the-Module]]) |

**Example:**
```
AT+BOOT
+BOOT=OK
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
| `msg_count` | uint8 | 1-255 (BLIND builds: 1-127) | 3 | Messages per sequence |
| `msg_interval_s` | uint32 | 1-4294967 (BLIND builds: 60-65535) | 60 | Seconds between messages |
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

Dumps or clears the event log (stored in SRAM2). It survives watchdog/software resets and STOP/STANDBY wake-ups while low power modes are in use. It is cleared by a power cycle, a SHUTDOWN wake-up, or a reset while low power is disabled (`AT+LPM=0x00`).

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

> **Console behaviour (UW_DOPPLER):** UART runs at **115200** baud (8N1). In STOP2 the
> UART has no clock: the **first received byte wakes the chip and is lost**. Send a
> bare `CR`, wait ~250 ms, then send the command. After a decoded command the console
> stays awake for a 30 s grace window. In **production builds (`DEBUG=0`)** the UART is
> torn down ~2 s after boot (silent sealed tag) — the magnet gesture (3 s hold →
> CONFIG mode) or a `DEBUG=1` build is required to get the console back.
>
> The dispatcher only accepts the `AT+CMD=?` (status) and `AT+CMD=<args>` (action)
> forms — a bare `AT+CMD` returns `+ERROR=1203`.

### AT+SWS

Salt Water Switch status / enable-disable.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+SWS=?` | `+SWS=<state>,<adc>,<air_bl>,<water_bl>,<thr_min>,<enabled>` |
| Action | `AT+SWS=<0\|1>` | `+OK` |

| Field | Description |
|-------|-------------|
| `state` | 0=unknown, 1=surface, 2=underwater |
| `adc` | Last raw ADC reading (0-4095) |
| `air_bl` / `water_bl` | NVM initial baselines (runtime-adapted values appear in the `[SWS]` logs) |
| `thr_min` | Configured threshold floor |
| `enabled` | 1=sampling active, 0=disabled |

**Warning:** `enabled` is persisted by `AT+SAVE` *and* by the automatic NVM save on
power-off. A temporary `AT+SWS=0` can therefore outlive a reboot if the tag powers
off before you re-enable it.

---

### AT+SWSCFG

SWS configuration (10 fields).

| Mode | Syntax |
|------|--------|
| Status | `AT+SWSCFG=?` → `+SWSCFG=<thr_min>,<thr_max>,<air_init>,<water_init>,<int_surf_ms>,<int_uw_ms>,<max_dive_s>,<min_surf_s>,<delay_min_us>,<delay_max_us>` |
| Action | `AT+SWSCFG=<same 10 fields>` → `+OK` |

| Field | Default | Description |
|-------|---------|-------------|
| `thr_min` | 13 | Detection threshold floor (ADC counts) |
| `thr_max` | 4095 | Threshold ceiling — keep 4095, sea water saturates the ADC |
| `air_init` / `water_init` | 50 / 750 | Initial baselines (runtime adapts from there) |
| `int_surf_ms` | 1000 | Sampling period at surface |
| `int_uw_ms` | 500 | Sampling period underwater |
| `max_dive_s` | 7200 | Dive timeout → recalibrate; ×3 → force surface |
| `min_surf_s` | 10 | **Surface lockout**: after a surface detection the state machine refuses to re-enter UNDERWATER for this long (anti wave-splash). Bench note: space dive/surface manipulations by more than this value. |
| `delay_min_us` / `delay_max_us` | 200 / 10000 | Excitation RC settle time bounds (linkit-v4 conform: max 10 ms) |

**Validation:** `thr_min < thr_max`, `water_init > air_init`, intervals > 0,
`delay_min ≤ delay_max ≤ 65535`.

---

### AT+SWSFORCE

Forces an immediate SWS measurement (status or action form accepted).

```
AT+SWSFORCE=?
+SWS=1,102
+OK
```

---

### AT+TXCFG

TX scheduling configuration (7 fields; legacy 4/5/6-field forms accepted, missing
fields keep their current value).

| Mode | Syntax |
|------|--------|
| Status | `AT+TXCFG=?` → `+TXCFG=<interval_s>,<growth%>,<max_interval_s>,<max_count>,<jitter%>,<cooldown_s>,<seq_restart_s>` |
| Action | `AT+TXCFG=<interval_s>,<growth%>,<max_interval_s>,<max_count>[,<jitter%>[,<cooldown_s>[,<seq_restart_s>]]]` |

| Field | Range | Default | Description |
|-------|-------|---------|-------------|
| `interval_s` | 1-65535 | 10 | Initial gap between TXs of a surface burst |
| `growth%` | 0-255 | 50 | Interval growth per TX: `T(n) = T0 × (1+g/100)^n` |
| `max_interval_s` | 1-65535 | 180 | Interval cap |
| `max_count` | 0-255 | 3 | TXs per sequence (0 = unlimited) |
| `jitter%` | 0-50 | 10 | Random ± applied to each interval (anti-collision) |
| `cooldown_s` | 0-65535 | 60 | Post-TX quiet time for **periodic** TXs. Does NOT delay the first TX of a re-surface — that one fires within the 0-500 ms anti-collision window. |
| `seq_restart_s` | 0-65535 | 120 | Once `max_count` is reached, a new sequence (new MC) starts after this much time at surface |

---

### AT+DEPLOY

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+DEPLOY=?` | `+DEPLOY=<0\|1>` |
| Action | `AT+DEPLOY=<0\|1>` | `+OK` |

`0` = config (SWS runs, no satellite TX). `1` = deployed (TX enabled).

---

### AT+SAVE

Persists the whole NVM config block (TX, SWS, deploy, LED, battery, rate, LB,
LPMTHR, PAYCFG…) to flash with CRC32. Config is **also auto-saved on power-off**
(magnet gesture or `AT+SHUTDOWN`).

---

### AT+LOG

Event log (SRAM2 ring). Survives watchdog/software resets while low power modes are in use, lost on power cycle or SHUTDOWN wake-up.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+LOG=?` | `+LOG=<count>` then one line per entry |
| Action | `AT+LOG=0` | Clears the log, `+OK` |

Entry format: `#NNN <sev> t=<tick> e=<type> s=<state> d=<data>` where `<sev>` is
`T/I/W/E`.

---

### AT+LED

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+LED=?` | `+LED=<0\|1\|2>` (`N/A` without RGB LED) |
| Action | `AT+LED=<0\|1\|2>` | `+OK` |

`0` off, `1` on, `2` on for 24 h then auto-off. Gesture/commissioning indications
(magnet phases, `AT+DIAG` cycle) bypass this gate on purpose.

---

### AT+BATCFG

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+BATCFG=?` | `+BATCFG=<min_tx_mV>,<current_mV>` |
| Action | `AT+BATCFG=<min_tx_mV>` | `+OK` |

TX is inhibited below `min_tx_mV`.

---

### AT+RATECFG / AT+RATE / AT+RATECLEAR

Global TX rate limiter — the only gate that can block even the first TX of a
surface event (last-resort battery protection).

| Command | Syntax | Response |
|---------|--------|----------|
| `AT+RATECFG=?` | status | `+RATECFG=<window_s>,<max_tx>` |
| `AT+RATECFG=<window_s>,<max_tx>` | action | `+OK` (persist with `AT+SAVE`) |
| `AT+RATE=?` | status | `+RATE=<count>,<max_tx>,<window_s>,<blocked>,<retry_in_s>` |
| `AT+RATECLEAR` (with `=`: `AT+RATECLEAR=1`) | action | wipes the ring, `+OK` |

Default **20 TX / 3600 s** (rolling hour). With 3-TX sequences that is about 6 surfacings per hour.
Size it against the expected animal behaviour (window 60 s to 7 days, max 256 TX; out-of-range values are clamped). When TXs mysteriously stop, check
`AT+RATE=?` first (`blocked=1` + `Rate limit hit` in the logs).

---

### AT+STATUS

One-line runtime snapshot (15 comma-separated fields).

```
AT+STATUS=?
+STATUS=<state>,<uptime_s>,<reset_count>,<crash_count>,<last_err>,<sws_state>,<sws_adc>,<bat_mV>,<deploy>,<tx_session>,<rate_count>,<rate_max>,<rate_blocked>,<lb_active>,<sws_fault>
```

`state`: app FSM (4 = MONITORING). `sws_state`: 0/1/2 as in `AT+SWS`.
`sws_fault`: bitfield, 0 = healthy.

---

### AT+DIAG

Commissioning self-test (action form, e.g. `AT+DIAG=1`): forces an SWS measurement,
reads battery and reed, and runs a ~3.6 s LED colour cycle (R, G, B solid then
W, V, C, Y soft-PWM) that bypasses `AT+LED=0`.

```
+DIAG=<sws_ok>,<sws_adc>,<bat_ok>,<bat_mV>,<reed_present>,<led_ok>,<sws_fault>
```

---

### AT+MODE

Query or switch the gesture-FSM mode (same transitions as the magnet gestures).

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+MODE=?` | `+MODE=<0\|1\|2>` |
| Action | `AT+MODE=<0\|1\|2>` | `+OK` |

`0` = OPERATIONAL (production: UART torn down ~50 ms after the `+OK`),
`1` = CONFIG (console + logs on, SWS paused), `2` = POWER_OFF request.

---

### AT+LOGLVL

Runtime log severity threshold.

| Value | Level |
|-------|-------|
| 0 | TRACE (firehose — SWS samples, STOP2 cycles; can saturate 115200 baud) |
| 1 | INFO (default) |
| 2 | WARNING |
| 3 | ERROR |
| 4 | NONE |

`AT+LOGLVL=?` → `+LOGLVL=<n>`, `AT+LOGLVL=<n>` → `+OK`. Resets to default on reboot.

---

### AT+UARTLOG

Gates spontaneous log output (AT responses always go out).
`AT+UARTLOG=?` → `+UARTLOG=<0|1>`; `AT+UARTLOG=<0|1>` → `+OK`.

---

### AT+PAYCFG

TX payload format + statistics sliding window. Persisted in NVM (v8).

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+PAYCFG=?` | `+PAYCFG=<format>,<window_h>` |
| Action | `AT+PAYCFG=<format>,<window_h>` | `+OK` |

| `format` | Frame |
|----------|-------|
| 0 | Legacy: 3-bit header `011` + last-position(8) + battery(7) + low-batt(1), zero-padded to the modulation size (LDA2/LDA2L get CRC8 at byte 23) |
| 1 | **Minimal F.6 Doppler frame, 24 bits**: `hdr(3)=011` + `avg_surface_min(5, saturates at 31)` + `battery(7, (mV-2700)/20)` + `low_batt(1)` + `CRC8(8)` (Argos poly 0x8380, init 0, over bits 0..15). batt/low sit at the stock F.6 offsets; the surface average replaces the last-position field and the CRC fills the reserved byte. Per-modulation size: VLDA4 24 bits, LDA2 32 (24-bit packet + envelope CRC8 at byte 3), LDK 128 (zero pad), LDA2L 196 (legacy CRC at byte 23). |

`window_h` (1-48): sliding window in hours feeding the average underwater/surface
episode durations (48 × 1 h buckets).

---

### AT+STATS

Sliding-window episode statistics (read-only).

```
AT+STATS=?
+STATS=<avg_uw_min>,<avg_surf_min>,<n_uw>,<n_surf>,<window_h>
```

Averages are per completed episode, in minutes, over the configured window.

---

### AT+LPMSTAT

Low-power telemetry (read-only).

```
AT+LPMSTAT=?
+LPMSTAT=<uptime_ms>,<stop2_ms>,<stop2_count>,<duty_awake_x1000>
```

`duty_awake_x1000` = awake fraction in 0.1 % units (e.g. `15` = 1.5 % awake).

---

### AT+LPMTHR

Event-driven LPM scheduler thresholds.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+LPMTHR=?` | `+LPMTHR=<spin_ms>,<sleep_ms>,<enabled>` |
| Action | `AT+LPMTHR=<spin_ms>,<sleep_ms>,<enabled>` | `+OK` |

Idle gaps shorter than `spin_ms` busy-wait; gaps above it go to STOP2 with an RTC
deadline wake (the historical SLEEP/LPTIM middle tier is retired). Constraint:
`sleep_ms ≥ spin_ms`. Persisted via `AT+SAVE`.

---

### AT+DUTYCFG

Legacy event-driven duty-cycle (pre-deadline-scheduler). Still functional.

| Mode | Syntax |
|------|--------|
| Status | `AT+DUTYCFG=?` → `+DUTYCFG=<uw_s>,<surf_s>,<en>,<shutdown_thr_s> (sb_wake=<0\|1>,tx_due=<0\|1>)` |
| Action | `AT+DUTYCFG=<uw_s>,<surf_s>,<en>[,<shutdown_thr_s>]` |

---

### AT+LBCFG / AT+LB

Low-battery mode: degraded TX cadence below a voltage threshold.

| Command | Response |
|---------|----------|
| `AT+LBCFG=?` | `+LBCFG=<enter_mV>,<exit_mV>,<tx_interval_s>,<tx_max_s>,<tx_max_count>` |
| `AT+LBCFG=<5 fields>` | `+OK` (`enter_mV=0` disables; otherwise `exit_mV > enter_mV`, 1500-5000 mV) |
| `AT+LB=?` | `+LB=<active>,<current_mV>,<enter_mV>,<exit_mV>` |

---

### AT+TXSTATS

Persistent TX counters (retention RAM).

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+TXSTATS=?` | `+TXSTATS=<attempts>,<done>,<timeouts>,<errors>,<consec_fail>,<worst_consec>` |
| Action | `AT+TXSTATS=0` | Clears counters |

---

### AT+PMLOG

Post-mortem flash log (dedicated page at `0x08032000`, survives VBAT loss). Reflashing the application (`make flash-app`, `make flash-full`, `make flash-recover`) or `make erase` erases it: dump it first.

| Mode | Syntax | Response |
|------|--------|----------|
| Status | `AT+PMLOG=?` | `+PMLOG=<count>` then `#NNN s=<sev> t=<type> st=<state> d=<data> tk=<tick_s> seq=<n>` per entry |
| Action | `AT+PMLOG=0` | Clears the log |

---

### AT+TEST

Forced TX burst for bench validation — bypasses surface/deploy/cooldown/backoff
gates (rate limiter still applies).

```
AT+TEST=<1..10>
+TEST=<queued>
+OK
```

---

### AT+RESET

`AT+RESET=1` → `+OK` then NVIC system reset (~100 ms later so the response flushes).

---

### AT+SHUTDOWN

`AT+SHUTDOWN=<wake_seconds>` (action only, strict parse — garbage is rejected).

| Value | Behaviour |
|-------|-----------|
| `0` | Magnet-only power-off: NVM save, PWR_LATCH release, STOP2 soft-off fallback when VDD is bench-maintained. Wake = reed/magnet (or NRST). |
| `1..131072` | RTC auto-wake after N seconds (cold boot, cause `[BP]`). |

UART drops right after `+OK`. Measured floor on SMD_STDALONE: ~21-24 µA.

---

### AT+STOPTEST / AT+STANDBYTEST

`AT+STOPTEST=<1..60>`: direct STOP2 entry, prints `+STOPTEST=woke` on RTC wake
(no cold boot). Production validation path.

`AT+STANDBYTEST=<1..60>`: legacy diagnostic — **STANDBY is broken on SMD_STDALONE**
(wakes in ~22 ms); kept only to exercise the entry/wake wiring. Production uses
STOP2.

---

## Parameter Persistence (Flash vs RAM)

Not all parameters survive a power cycle. The table below shows where each parameter is stored:

### Persisted in Flash (survive power cycle)

| Parameter | Command | Storage | Notes |
|-----------|---------|---------|-------|
| Device ID | `AT+ID` | Flash user data | One-time setup, provided by CLS |
| Device Address | `AT+ADDR` | Flash user data | One-time setup, provided by CLS |
| Security Key | `AT+SECKEY` | Flash user data | One-time setup, provided by CLS |
| Radio Config | `AT+RCONF` | Flash user data | Written immediately. `AT+SAVE_RCONF` is a no-op on SMD (kept for KIM compatibility). Send `AT+KMAC` after a change |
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
| **LPM allowed bitmap** | `AT+LPM` / SPI `WRITE_LPM` | Compile-time (`LPM=` flag, `0x0F` for the default SHUTDOWN build) | Kept across STANDBY wake (SRAM2), normally kept after NRST. Back to default after SHUTDOWN wake or power-on |
| **LPM forced mode** (v2) | `AT+LPM=0x<bitmap>,0x<forced>` / SPI `WRITE_LPM` 2 bytes | None | Lost after any STANDBY or SHUTDOWN wake: re-send after each wake if you rely on it |
| **MAC profile** | `AT+KMAC` | Compile-time (`MAC_PRFL=` flag) | Auto-loaded at boot from compile default |
| Event log | `AT+LOG` | Empty | In SRAM2: survives warm resets and STOP/STANDBY wake-ups while low power is in use, lost on power cycle or SHUTDOWN wake-up |
| SWS baselines | auto | From NVM or defaults | In SRAM2 retention, survives warm resets |

### Implications for Host Integration

**One-time setup** (after first flash):
```
AT+ID=<id>
AT+ADDR=<addr>
AT+SECKEY=<key>
AT+RCONF=<rconf>
AT+KMAC=1
```
These persist in flash. No need to re-send after power cycle. `AT+SAVE_RCONF` is not needed on the SMD module (harmless, returns `+OK`).

**Every boot** (if non-default values needed):
```
AT+TCXO_WU=100       ← only if you want faster than 2000ms default
AT+LPM=0x03          ← only if you want STOP as deepest mode (SLEEP + STOP allowed) instead of compile default
```

**No action needed at boot:**
- Radio config: already in flash since `AT+RCONF`
- MAC profile: auto-loaded from compile-time default
- Credentials (ID, ADDR, SECKEY): already in flash

---

## BLIND MAC Profile Usage

When using the BLIND MAC profile (`AT+KMAC=2,...`), transmissions are scheduled according to the profile configuration. The configuration bytes define:

1. **Tr (Repetition Period)**: Time between transmission attempts
2. **Number of retransmissions**: How many times to repeat the message
3. **Timing parameters**: Various timing constraints

For detailed BLIND profile configuration, refer to the Kineis documentation.