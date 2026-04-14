This guide describes the minimal steps required to power, connect, configure, and validate the Argos SMD module.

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

The SMD module requires **two independent power supplies**:

| Supply | Voltage Range | Description |
|--------|---------------|-------------|
| VDD MCU | 3.3 V | Main supply for the MCU |
| VDD RF | 1.8 V - 5.5 V | Radio power supply (PA) |

⚠️ These power domains are decoupled. If your design can provide sufficient voltage from 3.3V, you may use a single power line.

---

## 3. Hardware Connection

**Option 1: With Wings-SMD + Feather nRF52840**

The simplest setup uses an [Adafruit Feather nRF52840](https://www.adafruit.com/product/4062) with the Wings-SMD breakout board.

**Option 2: Direct Integration**

Connect to your host platform:
- **UART TX:** PA2
- **UART RX:** PA3
- **Wake-up pin:** PB3 (must be held HIGH to wake from deep sleep)

See [Wings-SMD Pinout](https://github.com/arribada/featherwings-argos-smd-hw/wiki/3-%E2%80%90-Details#pinout) for detailed signal mapping.

---

## 4. Firmware Verification

Once the UART interface is connected (9600 baud, 8N1):

**1. Verify firmware version:**
```
AT+FW=?
```
Expected response: `+FW=x.x.x`

**2. Test communication:**
```
AT+PING=?
```
Expected response: `+OK`

---

## 5. Module Configuration

Enter the configuration parameters provided by CLS. These are stored in flash (one-time setup):

```
AT+ID=XXXXXX
AT+ADDR=XXXXXXXX
AT+SECKEY=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

### Radio Configuration

Configure the radio modulation using the encrypted value from CLS:

**LDK Modulation:**
```
AT+RCONF=03921fb104b92859209b18abd009de96
```

**LDA2 Modulation:**
```
AT+RCONF=2c93600d6be3bac0ccfe9047c02c058e
```

**VLDA4 Modulation:**
```
AT+RCONF=efd2412f8570581457f2d982e76d44d7
```

⚠️ **Important:** After each radio configuration change, reload the MAC profile:
```
AT+KMAC=1
```

Reboot the device to ensure all parameters are correctly stored.

---

## 6. Configuration Verification

Read back all parameters:

```
AT+ID=?
AT+ADDR=?
AT+SECKEY=?
AT+RCONF=?
```

---

## 7. Sending a Test Message

To send a test transmission:

```
AT+TX=0011223344
```
Warning length depends on the modulation used :
<img width="1251" height="717" alt="image" src="https://github.com/user-attachments/assets/08bb35e6-159f-4dfe-9cd1-61a2a5c39446" />


---

## 8. Low Power Modes

Configure low-power mode:

```
AT+LPM=X
```

Available modes:

| Value | Mode | Description |
|-------|------|-------------|
| 0x00 | NONE | No low power |
| 0x01 | SLEEP | Light sleep (~1 mA) |
| 0x02 | STOP | Stop mode (~2 µA) |
| 0x04 | STANDBY | Standby mode (~450 nA) |
| 0x08 | SHUTDOWN | Deep shutdown (~30 nA) |

⚠️ **Important:** When using STANDBY or SHUTDOWN modes, the **PB3 pin must be held HIGH** to wake up the module.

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

Connect a 401 MHz compatible antenna to the u.FL connector before any transmission.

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
