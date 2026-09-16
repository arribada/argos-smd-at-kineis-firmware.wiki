This guide describes the minimal steps required to power, connect, configure, and validate the Argos SMD module.

> This guide applies to firmware **v2** (branch [`v2`](https://github.com/arribada/argos-smd-at-kineis-firmware/tree/v2), recommended). Differences with the `main` branch are noted where relevant.

---

## 1. Prerequisites

Before using the Argos SMD module, you must contact **CLS** to obtain:

- **ID** - Device identifier
- **ADDR** - 32-bit device address  
- **SECKEY** - Device Secret Key (16 bytes AES key)
- **Radio Configuration** - Encrypted configuration depending on modulation

These parameters are unique per device and must be provided by CLS.

---

## 2. Power Supply Requirements

The SMD module requires **two power supplies**:

| Supply | Pads | Voltage | Description |
|--------|------|---------|-------------|
| VDD | P31, P32 | 1.8 V to 3.6 V (3.3 V typical) | Main supply for the STM32WL55 MCU |
| VDD_EXTPA | P7, P8 | **3.3 V nominal** | Power amplifier supply. 3.3 V is required to reach the expected RF output power |
| VBAT | P30 | 1.55 V to 3.6 V | RTC/backup domain only. Not useful with the default firmware: tie it to VDD |

⚠️ These power domains are decoupled. VDD and VDD_EXTPA can share the same 3.3 V rail if it can deliver the PA transmit current. For a pre-certified design, supply VDD_EXTPA with a TPS63901 buck-boost regulator (see [Hardware](https://github.com/arribada/argos-smd-hw/wiki/Hardware)).

---

## 3. Hardware Connection

**Option 1: With Wings-SMD + Feather nRF52840**

The simplest setup uses an [Adafruit Feather nRF52840](https://www.adafruit.com/product/4062) with the Wings-SMD breakout board.

**Option 2: Direct Integration**

Connect to your host platform:

**UART (default build, 9600 baud, 8N1)**
- **UART TX:** PA2 (pad P5)
- **UART RX:** PA3 (pad P4)

**SPI (build with `COMM=SPI`)**
- **SCK:** PA1 (pad P3)
- **MISO:** PB4 (pad P2)
- **MOSI:** PB5 (pad P22)
- **NSS:** PA15 (pad P24)

**Wake-up pin:** PB3 (pad P23). Keep it LOW while the module sleeps, drive it HIGH to wake it from STANDBY/SHUTDOWN. See [Wake-up sequence](8-‐-Low-Power-Modes#wake-up-sequence-host-side).

⚠️ **Firmware v2 default build (`LPM=SHUTDOWN`):** deep sleep is allowed by default. When PB3 is LOW (or not connected) and the module is idle, it enters STANDBY about 50 ms later and no longer answers on UART until a rising edge on PB3. If your design does not drive the wake-up pin, either:
- keep PB3 HIGH (the module then never enters any low power mode), or
- limit the allowed modes after each power-on or reset with `AT+LPM=0x03` (sent while PB3 is HIGH, the setting is not stored in flash), or
- build the firmware with `LPM=STOP`.

The `main` branch firmware (default `LPM=SLEEP`) is not affected.

See [Wings-SMD Pinout](https://github.com/arribada/featherwings-argos-smd-hw/wiki/3-%E2%80%90-Details#pinout) for detailed signal mapping.

---

## 4. Firmware Verification

Once the UART interface is connected (9600 baud, 8N1):

**1. Verify firmware version:**
````
AT+FW=?
````
Expected response: `+FW=x.x.x`

**2. Test communication:**
````
AT+PING=?
````
Expected response: `+OK`

---

## 5. Module Configuration

Enter the configuration parameters provided by CLS. They are written to flash immediately (one-time setup):

````
AT+ID=XXXXXX
AT+ADDR=XXXXXXXX
AT+SECKEY=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
````

### Radio Configuration

Configure the radio modulation using the encrypted value from CLS:

**LDK Modulation:**
````
AT+RCONF=03921fb104b92859209b18abd009de96
````

**LDA2 Modulation:**
````
AT+RCONF=2c93600d6be3bac0ccfe9047c02c058e
````

**VLDA4 Modulation:**
````
AT+RCONF=efd2412f8570581457f2d982e76d44d7
````

On the SMD module, `AT+RCONF` writes the radio configuration to flash immediately: no save command is needed.

> `AT+SAVE_RCONF` is accepted for compatibility with KIM modules (where the radio configuration must be saved explicitly), but it has no effect on the SMD module.

⚠️ **Important:** after each radio configuration change, reload the MAC profile so the new configuration is used:
````
AT+KMAC=1
````

---

## 6. Configuration Verification

Read back all parameters:

````
AT+ID=?
AT+ADDR=?
AT+SECKEY=?
AT+RCONF=?
````

`AT+RCONF=?` returns the decoded configuration, not the hex value: `+RCONF=<min_freq>,<max_freq>,<rf_level>,<modulation>` (e.g. `+RCONF=401620000,401680000,22,LDA2`).

> Status queries always use the `=?` form. `AT+ID?` (without `=`) is not recognised.

---

## 7. Sending a Test Message

To send a test transmission:

````
AT+TX=0011223344
````
⚠️ The maximum payload length depends on the modulation in the radio configuration: LDA2 and LDA2L 24 bytes, LDK 16 bytes, VLDA4 3 bytes. Shorter payloads are zero-padded. The module waits for the TCXO warm-up (default 2 s) before replying.
<img width="1251" height="717" alt="image" src="https://github.com/user-attachments/assets/08bb35e6-159f-4dfe-9cd1-61a2a5c39446" />


---

## 8. Low Power Modes

Configure the allowed low-power modes (hexadecimal only, decimal values are rejected):

````
AT+LPM=0x<bitmap>
AT+LPM=0x<bitmap>,0x<forced>
AT+LPM=?
````

The value is a **bitmap of allowed modes**: when idle, the module requests STANDBY and is limited to the deepest mode allowed by the bitmap (SHUTDOWN is only used when forced). The optional second value (firmware v2 only) forces a specific mode, `0x00` clears it.

| Value | Mode | Measured current (SMD_PA, UART) |
|-------|------|-------------------|
| 0x00 | NONE | 5.5 mA |
| 0x01 | SLEEP | 2.5 mA |
| 0x02 | STOP | 1.38 mA |
| 0x04 | STANDBY | ~0.93 µA |
| 0x08 | SHUTDOWN | ~0.93 µA |

Examples: `AT+LPM=0x03` allows SLEEP and STOP only. `AT+LPM=0x0F,0x04` allows all modes and forces STANDBY.

⚠️ **Important:** STANDBY and SHUTDOWN can only be exited through the wake-up pin **PB3 (pad P23)**, the RTC or a reset, and they restart the firmware (cold boot). No command is needed to wake the module: keep PB3 **LOW** while the module sleeps (never floating) and drive it **HIGH** to wake it. While PB3 is HIGH and the allowed bitmap includes STANDBY or SHUTDOWN (default `0x0F`), the module enters no low power mode at all, not even SLEEP or STOP. With `AT+LPM=0x03` PB3 is ignored and SLEEP/STOP are used. PB3 is shared with SWO.

See [Low Power Modes](8-‐-Low-Power-Modes) and the [Wake-up sequence](8-‐-Low-Power-Modes#wake-up-sequence-host-side) for details.

---

## 9. Boot Timing and Communication Delays

### UART Timing (9600 baud, 8N1)

| Phase | Delay after power ON | Notes |
|-------|---------------------|-------|
| MCU boot complete | ~25ms | Clocks, GPIO, peripherals initialized |
| UART ready (RX active) | ~25ms | `MGR_AT_CMD_start()` called |
| `AT+PING` responds | **100ms** recommended | MAC init may still be running |
| MAC profile ready (TX possible) | ~75-100ms | `KNS_MAC_INIT` processed by stack |
| First `AT+TX` safe | **150ms** | MAC + radio fully initialized |

**Recommended:** Wait **100ms** after power ON before sending the first AT command.

Each AT command at 9600 baud takes ~12ms to transmit (12 chars x 10 bits / 9600). The response `+OK\r\n` takes ~4ms. A full PING round-trip is ~17ms.

### SPI Timing

> SPI timing, `DFU_ENTER` and the bootloader require firmware **v2**.

| Phase | Delay | Notes |
|-------|-------|-------|
| Power ON to first PING | **100ms** | MCU boot ~25ms + MAC init ~50ms + margin |
| Between CMD and NOP transaction | **30ms** | Standard for all commands |
| After SAVE_RCONF (flash write) | **100ms** extra | Flash erase+write ~50ms, IRQs disabled |
| After initiate_tx to first MAC_STATUS poll | **3000ms** | TCXO warmup + PA boot + margin |
| MAC_STATUS poll interval | 500-1000ms | Until TX_DONE or timeout |
| TX timeout (total) | **10000ms** | TCXO + PA + RF TX |
| After DFU_ENTER ACK to DFU start | **200ms** | SMD reboots to bootloader |
| Minimum inter-transaction gap | **1ms** | DMA re-arm time |

### SPI Response Patterns (first byte on MISO)

| Byte | Meaning | Host action |
|------|---------|-------------|
| `0x55` | A+ response frame | Parse normally |
| `0xAA` | Idle (no response ready) | Retry after 30ms |
| `0xBB` | BUSY (flash write in progress) | Retry after 100ms |
| `0x00` | DMA not armed or SPI error | Retry, if persistent: reset SPI |

---

## 10. Connect Antenna

Connect a 401 MHz compatible antenna before any transmission:
- **Wings-SMD:** u.FL connector on the board.
- **Direct integration:** pad P18 (50 Ω). A PI filter (matching network) on the antenna line is recommended, see [Hardware](https://github.com/arribada/argos-smd-hw/wiki/Hardware).

Test communication with:
- Adalm-PLUTO SDR + EmulSat software (from CLS)
- Or directly with satellite

---

## 11. Next Steps

- **For AT command interface:** See the [AT Commands Reference](4-‐-AT-Commands-Reference) for all commands
- **For custom firmware integration:** See the [Development Guide](6-‐-Development-guide)
- **For hardware details:** See the [Wings-SMD Wiki](https://github.com/arribada/featherwings-argos-smd-hw/wiki)
- **For certification:** Test with Adalm-PLUTO + EmulSat, then submit IQ records to CLS

---

## Additional Resources

| Resource | Link |
|----------|------|
| Wings-SMD Quick Start | [GitHub Wiki](https://github.com/arribada/featherwings-argos-smd-hw/wiki/2-%E2%80%90-Quick-start) |
| Arduino Example | [GitHub Repo](https://github.com/arribada/argos-smd-test-arduino) |
| Zephyr Driver | [GitHub Repo](https://github.com/arribada/argos-smd-driver-zephyr) |
| Buy Module | [Arribada Store](https://arribada.org/arribada-smd/) |