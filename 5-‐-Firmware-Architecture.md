This page describes the internal architecture of the Argos SMD AT Kineis Firmware.

---

## Overview

The firmware follows a layered architecture with clear separation between application, protocol stack, and hardware abstraction layers.

```
┌─────────────────────────────────────────────────────────┐
│           Application Layer                             │
│    (AT Command Parser / SPI Command Parser)             │
├─────────────────────────────────────────────────────────┤
│              Kineis Stack                               │
│  ┌──────────────────────────────────────────────────┐   │
│  │          MAC Layer (L2)                          │   │
│  │   ┌─────────────┐  ┌─────────────────────┐       │   │
│  │   │ BASIC       │  │ BLIND               │       │   │
│  │   │ Profile     │  │ Profile             │       │   │
│  │   └─────────────┘  └─────────────────────┘       │   │
│  ├──────────────────────────────────────────────────┤   │
│  │          L1 Services                             │   │
│  │      (TX/RX, Frame Encoder/Decoder)              │   │
│  └──────────────────────────────────────────────────┘   │
├─────────────────────────────────────────────────────────┤
│              KNS_RF Driver                              │
│        (Radio Abstraction Layer)                        │
├─────────────────────────────────────────────────────────┤
│              MCU Wrappers                               │
│    (NVM, AES, Timer, Misc, SPI Driver)                  │
├─────────────────────────────────────────────────────────┤
│              STM32 HAL                                  │
│    (GPIO, SPI, UART, RTC, SubGHz Radio)                 │
├─────────────────────────────────────────────────────────┤
│              Hardware                                   │
│    (STM32WL55 + GR5504 PA)                              │
└─────────────────────────────────────────────────────────┘
```

---

## Communication Interfaces

The firmware supports two communication interfaces with the host, selectable at compile time via the `COMM` variable.

### UART Interface (Default)

```
┌─────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────┐
│  Host   │────▶│  MGR_AT_CMD │────▶│  KNS_Q      │────▶│  MAC    │
│ (UART)  │     │  (parser)   │     │ (APP2MAC)   │     │ Layer   │
└─────────┘     └─────────────┘     └─────────────┘     └────┬────┘
                                                              │
┌─────────┐     ┌─────────────┐     ┌─────────────┐          │
│  Host   │◀────│  MGR_AT_CMD │◀────│  KNS_Q      │◀─────────┘
│ (UART)  │     │  (response) │     │ (MAC2APP)   │
└─────────┘     └─────────────┘     └─────────────┘
```

- **Peripheral / pins:** LPUART1, PA2 = TX (module pad P5), PA3 = RX (module pad P4)
- **Baud rate:** 9600 bps 8N1 (GUI, STDLN, DOPPLER); 115200 bps for `APP=UW_DOPPLER`
- **Protocol:** ASCII AT commands
- **Build:** `make COMM=UART` (default)

### SPI Interface (Slave Mode)

```
┌─────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────┐
│  Host   │────▶│ MGR_SPI_CMD │────▶│  KNS_Q      │────▶│  MAC    │
│  (SPI)  │     │  (parser)   │     │ (APP2MAC)   │     │ Layer   │
└─────────┘     └─────────────┘     └─────────────┘     └────┬────┘
                                                              │
┌─────────┐     ┌─────────────┐     ┌─────────────┐          │
│  Host   │◀────│ MGR_SPI_CMD │◀────│  KNS_Q      │◀─────────┘
│  (SPI)  │     │  (response) │     │ (MAC2APP)   │
└─────────┘     └─────────────┘     └─────────────┘
```

- **Mode:** SPI Slave on SPI1
- **Protocol:** Binary command/response
- **Build:** `make COMM=SPI`

**SPI Pin Configuration:**

| Signal | Pin | Description |
|--------|-----|-------------|
| MOSI | PB5 (pad P22) | Master Out Slave In |
| MISO | PB4 (pad P2) | Master In Slave Out |
| SCK | PA1 (pad P3) | Serial Clock |
| NSS | PA15 (pad P24) | Chip Select (active low). In v2 its falling edge also wakes the module from STOP: the first transaction after a STOP wake may be lost, retry it |

**SPI Driver Features:**
- Non-blocking interrupt-driven transfers
- Automatic retry mechanism (3 retries max)
- Hardware reset on persistent errors
- Error recovery with full peripheral reinitialization

---

### Queue System

Two main queues for inter-layer communication:

| Queue | Direction | Purpose |
|-------|-----------|---------|
| `KNS_Q_DL_APP2MAC` | App → MAC | Commands (send data, init profile, etc.) |
| `KNS_Q_UL_MAC2APP` | MAC → App | Events (TX done, errors, etc.) |

---

## Project Structure

```
argos-smd-at-kineis-firmware/
├── Core/
│   ├── Inc/
│   │   ├── main.h              # Pin definitions, BSP include selection
│   │   ├── bsp/                # Board Support Packages
│   │   │   ├── bsp_smd_pa.h    # SMD with external PA
│   │   │   ├── bsp_smd_nopa.h  # SMD without external PA
│   │   │   ├── bsp_smd_stdalone.h # Standalone (LED, Reed, VBAT, MCU_DONE)
│   │   │   └── bsp_smd_op.h    # Operational board
│   │   ├── adc.h               # ADC peripheral (SWS, VBAT)
│   │   └── usart.h             # UART peripheral
│   ├── Src/
│   │   ├── main.c              # Application entry point, DFU check
│   │   ├── gpio.c              # GPIO configuration
│   │   ├── spi.c               # SPI peripheral init
│   │   ├── usart.c             # UART peripheral init
│   │   ├── adc.c               # ADC peripheral init
│   │   ├── app_header.c        # Application header (for bootloader)
│   │   └── stm32wlxx_it.c      # Interrupt handlers
│   └── Startup/
├── Bootloader/
│   ├── Inc/
│   │   └── bl_config.h         # Bootloader config, memory map, commands
│   ├── Src/
│   │   ├── bl_main.c           # Bootloader entry point, state machine
│   │   ├── bl_flash.c          # Flash operations (erase/write/verify)
│   │   ├── bl_uart.c           # UART DFU protocol
│   │   ├── bl_spi.c            # SPI DFU protocol
│   │   └── bl_spi_protocol.c   # SPI A+ framing
│   ├── Makefile                # Bootloader-specific Makefile
│   └── STM32WL55XX_BL.ld       # Bootloader linker script (32KB @ 0x08033000)
├── Kineis/
│   ├── App/
│   │   ├── kns_app.c           # GUI/Standalone application
│   │   ├── kns_app_doppler.c   # DOPPLER application (periodic tracker)
│   │   ├── kns_app_doppler.h
│   │   ├── kns_app_uw_doppler.c # UW_DOPPLER application (underwater tracker)
│   │   ├── kns_app_uw_doppler.h
│   │   ├── Managers/
│   │   │   ├── MGR_AT_CMD/     # AT command parser (UART)
│   │   │   │   └── Src/
│   │   │   │       ├── mgr_at_cmd.c
│   │   │   │       ├── mgr_at_cmd_list.c
│   │   │   │       ├── mgr_at_cmd_list_general.c
│   │   │   │       ├── mgr_at_cmd_list_user_data.c
│   │   │   │       ├── mgr_at_cmd_list_doppler.c    # DOPPLER AT commands
│   │   │   │       ├── mgr_at_cmd_list_uw_doppler.c # UW_DOPPLER AT commands
│   │   │   │       ├── mgr_at_cmd_list_mac.c
│   │   │   │       └── mgr_at_cmd_list_certif.c
│   │   │   ├── MGR_SPI_CMD/    # SPI command parser
│   │   │   ├── MGR_ERR/        # Error tracking (TAMP backup registers)
│   │   │   ├── MGR_WDG/        # IWDG watchdog management (16s timeout)
│   │   │   ├── MGR_EVTLOG/     # Event logger (SRAM2 circular buffer)
│   │   │   ├── MGR_SWS/        # Salt Water Switch driver (UW_DOPPLER)
│   │   │   ├── MGR_NVM/        # NVM config persistence with CRC32
│   │   │   ├── MGR_LED/        # RGB LED driver (SMD_STDALONE)
│   │   │   ├── MGR_REED/       # Reed switch driver (SMD_STDALONE)
│   │   │   └── MGR_BAT/        # Battery monitoring (SMD_STDALONE)
│   │   ├── Mcu/
│   │   │   └── Src/
│   │   │       └── mcu_spi_driver.c
│   │   └── Kineis_os/
│   │       ├── KNS_OS/         # Cooperative scheduler
│   │       └── KNS_Q/          # Queue management
│   ├── Extdep/
│   │   ├── Conf/
│   │   │   └── kineis_sw_conf.h
│   │   └── Mcu/
│   │       └── Src/
│   │           ├── mcu_misc.c      # PA control, TCXO, RF settings
│   │           ├── mcu_nvm.c       # Flash/NVM operations
│   │           ├── mcu_flash.c     # Flash read/write/erase, WKU counter
│   │           ├── mcu_aes.c       # AES encryption
│   │           └── mcu_tim.c       # Timer wrappers
│   ├── Lib/
│   │   ├── libkineis.a         # Pre-compiled Kineis stack
│   │   └── libknsrf_wl.a      # Pre-compiled RF driver
│   └── Lpm/
│       └── Src/
│           ├── lpm.c           # Low power manager
│           └── mgr_lpm.c       # LPM client registration
├── Tools/
│   ├── create_dfu.py           # Generate DFU binary from ELF
│   ├── dfu_tool.py             # UART DFU client
│   └── merge_firmware.py       # Merge app + bootloader binaries
├── Tests/
│   └── unit/                   # Unit tests (SWS, NVM, evtlog, etc.)
├── Drivers/
│   ├── CMSIS/
│   └── STM32WLxx_HAL_Driver/
├── Makefile
└── STM32WL55XX_FLASH_APP.ld    # App linker script (200KB app + 4KB PMLOG, bootloader after it)
```

---

## Layer Descriptions

### Application Layer

**AT Command Mode (UART - `COMM=UART`)**

The AT command parser handles UART communication with the host:

- Receives commands via UART (9600 baud)
- Parses command syntax (`AT+CMD=params` action, `AT+CMD=?` status; `AT+CMD?` is rejected with `+ERROR=1203`)
- Calls appropriate Kineis stack functions
- Returns responses to host (+OK, +ERROR=code, +CMD=value)

**SPI Command Mode (`COMM=SPI`)**

The SPI command parser handles binary communication:

- Receives commands via SPI slave interface
- Parses binary command/parameter format
- Supports same functionality as AT commands
- Returns binary status and data responses
- TX result is **polled**: the master polls `CMD_MAC_STATUS` (0x03) until `MAC_TX_DONE`; the TX **frame handler** is then read via the separate command `CMD_READ_TX_HDLR` (**0x40**, `int16` little-endian). Because it is a separate command, the `MAC_STATUS` response stays 2 bytes — existing masters are unaffected. See the [[BLIND Mode & TX Signaling|10-‐-BLIND-Mode-and-TX-Signaling]] page.

**Standalone Mode (`APP=STDLN`)**

Autonomous one-shot operation without host:

- Sends a single message at startup
- Enters low power mode

**DOPPLER Mode (`APP=DOPPLER`)**

Periodic satellite tracker for surface deployment:

- Configurable sequences: N messages with fixed interval, then deep sleep
- Two scheduling modes:
  - **MCU_DONE (TPL5111)**: External timer power-cycles the board (SMD_STDALONE)
  - **RTC wakeup**: MCU enters SHUTDOWN, wakes via RTC timer (SMD_PA, SMD_OP)
- Deploy mode: UART boot window (5s) then UART de-init for power savings
- NVM persistence with CRC32 integrity and v2→v3 migration
- State machine: BOOT → CHECK_SCHEDULE → INIT_MAC → SEND_MSG → WAIT_TX_DONE → SEQUENCE_DONE

**UW_DOPPLER Mode (`APP=UW_DOPPLER`)**

Autonomous underwater/surface tracker:

- Salt Water Switch (SWS) for surface/dive detection with adaptive baselines
- Exponential TX interval growth upon surface detection: `T(n) = T_initial * (1+growth/100)^n`
- Reed switch gestures: hold 3 s to switch mode, hold 6 s to request shutdown, then confirm with a second magnet touch within 2 s (without it the request expires)
- NVM config persistence with CRC32 and version migration
- Deploy mode: UART boot window (5s) then UART de-init
- Runs continuously (STOP mode between tasks, no SHUTDOWN during operation)

---

### DFU Bootloader

The firmware includes a DFU bootloader at 0x08033000 for field firmware updates:

- Supports both UART (AT+DFU commands) and SPI (binary A+ protocol)
- Auto-detects protocol at boot (3-second timeout)
- CRC-32 verification before jump to application
- Application header validation (magic, version, compatibility)
- Entered via `AT+BOOT` (UART) or `CMD_DFU_ENTER` 0x3F (SPI): the app writes a DFU flag in non-initialised SRAM (0x2000FFF8) and jumps directly to the bootloader

---

### Kineis Stack (libkineis.a)

The Kineis stack is provided as a pre-compiled library.

**MAC Layer (L2)**

| Component | Description |
|-----------|-------------|
| BASIC Profile | Immediate transmission, no scheduling |
| BLIND Profile | Periodic transmission with repetitions |
| Frame Encoder | Builds Argos-compliant frames |
| Frame Decoder | Parses downlink frames (future) |

**L1 Services**

| Service | Description |
|---------|-------------|
| TX Service | Handles RF transmission |
| RX Service | Handles RF reception (future) |

---

### MCU Wrappers

The stack interfaces with hardware through wrapper functions:

**kns_rf.c / kns_rf.h**

Radio driver abstraction:
- `KNS_RF_init()` - Initialize radio
- `KNS_RF_tx()` - Start transmission
- `KNS_RF_stop()` - Stop radio

**mcu_nvm.c / mcu_nvm.h**

Non-volatile memory management:
- `MCU_NVM_getMC()` / `MCU_NVM_setMC()` - Message counter
- `MCU_NVM_getRadioConfZonePtr()` - Radio configuration
- `MCU_NVM_get_addr()` - Device address
- `MCU_NVM_setID()` / `MCU_NVM_setAddr()` - Set credentials

**mcu_aes.c / mcu_aes.h**

AES-128-CBC encryption:
- `MCU_AES_init()` - Initialize with key
- `MCU_AES_encrypt()` - Encrypt data
- `MCU_AES_decrypt()` - Decrypt data
- `MCU_AES_get_device_sec_key()` / `MCU_AES_set_device_sec_key()` - Security key management

**mcu_tim.c / mcu_tim.h**

Timer management:
- `MCU_TIM_init()` - Initialize timer
- `MCU_TIM_start()` - Start timer
- `MCU_TIM_stop()` - Stop timer

**mcu_misc.c / mcu_misc.h**

Miscellaneous hardware control:
- `MCU_MISC_turn_on_pa()` / `MCU_MISC_turn_off_pa()` - Power Amplifier control
- `MCU_MISC_TCXO_Force_State()` - TCXO oscillator control
- `MCU_MISC_TCXO_get_warmup()` / `MCU_MISC_TCXO_set_warmup()` - TCXO timing
- `MCU_MISC_getSettingsHwRf()` - Get RF hardware settings

**mcu_spi_driver.c / mcu_spi_driver.h** (SPI mode only)

SPI slave driver:
- `MCU_SPI_DRIVER_register()` - Register SPI handle and callback
- `MCU_SPI_DRIVER_read()` - Start non-blocking RX
- `MCU_SPI_DRIVER_writeread()` - Start non-blocking TX/RX
- `MCU_SPI_DRIVER_reset()` - Full peripheral reset on errors

---

## RF Architecture

### Hardware Configuration

The RF path depends on the `BOARD` variable (v2): `SMD_PA`, `SMD_STDALONE` and `SMD_OP` use the external GR5504 PA (diagram "KRD_FW_MP" below), `SMD_NOPA` uses the internal HPA (diagram "KRD_FW_LP"). On the `main` branch the equivalent variable is `KRD_BOARD=KRD_FW_MP|KRD_FW_LP`.

```
┌─────────────────────────────────────────────────────────────────────┐
│                     KRD_FW_MP (External PA)                        │
│                                                                     │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐             │
│  │ STM32WL55   │    │   GR5504    │    │   Antenna   │             │
│  │ SubGHz Radio│───▶│ PA (+36dB)  │───▶│   401 MHz   │             │
│  │ (LPA mode)  │    │             │    │             │             │
│  └─────────────┘    └──────┬──────┘    └─────────────┘             │
│                            │                                        │
│                    PA Control (PC0/PC1)                            │
│                                                                     │
│  Max Output: +26 dBm (RFIC -17 to +15 dBm + 36 dB gain)           │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                     KRD_FW_LP (Internal PA)                        │
│                                                                     │
│  ┌─────────────┐                       ┌─────────────┐             │
│  │ STM32WL55   │                       │   Antenna   │             │
│  │ SubGHz Radio│──────────────────────▶│   401 MHz   │             │
│  │ (HPA mode)  │                       │             │             │
│  └─────────────┘                       └─────────────┘             │
│                                                                     │
│  Max Output: +22 dBm (internal High Power Amplifier)               │
└─────────────────────────────────────────────────────────────────────┘
```

### Power Amplifier Control (KRD_FW_MP only)

The external GR5504 Power Amplifier is controlled via GPIO pins defined in `main.h`:

| Pin | Port | Name | Function |
|-----|------|------|----------|
| PC0 | GPIOC | `PA_PSU_EN` | Power supply enable |
| PC1 | GPIOC | `PA_PSU_SEL` | Voltage selection |

**Power ON Sequence** (in `mcu_misc.c`):

```c
// 1. Configure GPIOs as outputs
GPIO_InitStruct.Pin = PA_PSU_EN_Pin;
GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
GPIO_InitStruct.Pull = GPIO_PULLDOWN;
HAL_GPIO_Init(PA_PSU_EN_GPIO_Port, &GPIO_InitStruct);

GPIO_InitStruct.Pin = PA_PSU_SEL_Pin;
GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
GPIO_InitStruct.Pull = GPIO_PULLUP;
HAL_GPIO_Init(PA_PSU_SEL_GPIO_Port, &GPIO_InitStruct);

// 2. Set voltage selection HIGH first
HAL_GPIO_WritePin(PA_PSU_SEL_GPIO_Port, PA_PSU_SEL_Pin, GPIO_PIN_SET);
DELAY_MS(10);

// 3. Enable PA power supply
HAL_GPIO_WritePin(PA_PSU_EN_GPIO_Port, PA_PSU_EN_Pin, GPIO_PIN_SET);
DELAY_MS(MCU_PA_BOOTDELAY_MS);  // Wait for PA to stabilize
```

**Power OFF Sequence** (v2, `MCU_MISC_turn_off_pa()`):

```c
// 1. Disable PA power: PA_PSU_EN (PC0, pad P9) LOW, push-pull with pull-down
HAL_GPIO_WritePin(PA_PSU_EN_GPIO_Port, PA_PSU_EN_Pin, GPIO_PIN_RESET);

// 2. PA_PSU_SEL (PC1, pad P10) stays an output driven HIGH (3.3 V selection
//    on the TPS63901), not LOW and not analog. On SMD_STDALONE PC1 is not
//    touched (held HIGH by an external resistor). SMD_NOPA: nothing to do
HAL_GPIO_WritePin(PA_PSU_SEL_GPIO_Port, PA_PSU_SEL_Pin, GPIO_PIN_SET);
```

In STANDBY/SHUTDOWN the PWR controller keeps a pull-down on PC0 and a pull-up on PC1.

### RF Settings by Hardware Variant

| Parameter | KRD_FW_MP | KRD_FW_LP |
|-----------|-----------|-----------|
| RFIC PA Mode | LPA (Low Power Amplifier) | HPA (High Power Amplifier) |
| RFIC Power Range | -17 to +15 dBm | -9 to +22 dBm |
| External PA Gain | +36 dB | 0 dB (none) |
| Max Output Power | +26 dBm | +22 dBm |
| External PA Control | PC0, PC1 | Not used |

### RF Specifications

| Parameter | Value |
|-----------|-------|
| Frequency | 401 MHz (Argos) |
| Max Power | +26 dBm (MP) / +22 dBm (LP) |
| Modulations | LDA2, LDA2L, VLDA4, LDK, HDA4 |
| Certification | CLS/CNES |

---

## Event-Driven Architecture

The firmware uses an event-driven model with queues:

```
┌─────────────┐     Events      ┌─────────────┐
│ Application │ ───────────────► │ Kineis Stack │
│             │ ◄─────────────── │             │
└─────────────┘    Responses     └─────────────┘
                                       │
                                       ▼
                               ┌─────────────┐
                               │  RF Driver  │
                               └─────────────┘
                                       │
                               Interrupts
                                       │
                                       ▼
                               ┌─────────────┐
                               │  Hardware   │
                               └─────────────┘
```

### Event Types

**Application to MAC (APP2MAC):**
- `KNS_MAC_SEND_DATA` - Send user message
- `KNS_MAC_INIT` - Initialize MAC profile
- `KNS_MAC_STOP_SEND_DATA` - Stop transmission
- `KNS_MAC_RX_START` / `KNS_MAC_RX_STOP` - Control RX mode

**MAC to Application (MAC2APP):**
- `KNS_MAC_TX_DONE` - Transmission complete
- `KNS_MAC_TX_TIMEOUT` - Transmission timeout
- `KNS_MAC_TXACK_DONE` / `KNS_MAC_TXACK_TIMEOUT` - ACK status
- `KNS_MAC_RX_RECEIVED` - Data received
- `KNS_MAC_SAT_DETECTED` / `KNS_MAC_SAT_LOST` - Satellite status
- `KNS_MAC_OK` / `KNS_MAC_ERROR` - Command status

---

## Memory Layout

### Flash (256 KB)

| Section | Address | Size | Description |
|---------|---------|------|-------------|
| Application | 0x08000000 | 204 KB | App code, ISR vector, app header |
| App Header | 0x08000200 | 256 B | Version, CRC, build info (within app) |
| DFU Bootloader | 0x08033000 | 32 KB | Firmware update bootloader |
| Flash User Data | 0x0803B000 | 20 KB | Kineis NVM, credentials (preserved) |

### RAM (64 KB total)

| Region | Address | Size | Description |
|--------|---------|------|-------------|
| RAM1 | 0x20000000 | 32 KB | Main RAM (stack, heap, BSS) |
| SRAM2 | 0x20008000 | 32 KB | Kineis context, event log, SWS baselines (retained) |
| DFU flag | 0x2000FFF8 | 8 B | DFU request flag (non-initialized) |

### Special Sections

| Section | Location | Description |
|---------|----------|-------------|
| .knsCtxtData | RAM2 | Kineis context (initialized) |
| .knsCtxtBss | RAM2 | Kineis context (uninitialized) |
| .retentionRamData | RAM2 | LPM retention data |
| .lpmSection | RTC_BKPR | LPM context |
| .msgCntSectionData | RTC_BKPR | Message counter |

---

## Task Scheduling

The firmware uses a cooperative scheduler (Kineis OS):

| Task | Priority | Description |
|------|----------|-------------|
| Kineis Stack | High | Protocol processing |
| LPM Manager | Medium | Power mode control |
| Application | Low | AT/SPI commands / User app |

---

## Power Management

The firmware supports multiple low power modes:

| Mode | CPU | RAM | Peripherals | Wake Sources |
|------|-----|-----|-------------|---------------|
| SLEEP | Sleep | Retained | Active | Any interrupt |
| STOP (STOP2) | Stop | Retained | Stopped (radio kept powered) | EXTI (UART RX, SPI NSS in SPI builds), RTC |
| STANDBY | Off | SRAM2 only | Off, radio de-initialised | PB3 rising edge (WKUP3, pad P23), RTC, NRST, IWDG (DOPPLER/UW_DOPPLER only). Exit = cold boot |
| SHUTDOWN | Off | Lost | Off, radio de-initialised | PB3 rising edge (WKUP3, pad P23), RTC, NRST. Exit = cold boot |

STANDBY and SHUTDOWN are never entered while PB3 is HIGH. See [[Low Power Modes|8-‐-Low-Power-Modes]] for the host wake-up sequence.

---

## Interrupt Handling

| IRQ | Priority | Handler | Description |
|-----|----------|---------|-------------|
| SUBGHZ_Radio | 0 (highest) | SUBGHZ_Radio_IRQHandler | RF events |
| SPI1 + DMA1 ch1/ch2 | 2 | SPI1_IRQHandler, DMA1_Channel1/2_IRQHandler | SPI commands (SPI mode) |
| EXTI15_10 | 2 | EXTI15_10_IRQHandler | NSS (PA15) wake from STOP (SPI builds) |
| EXTI3 or EXTI9_5 | 2 | EXTI3_IRQHandler / EXTI9_5_IRQHandler | Reed switch (UW_DOPPLER, SMD_STDALONE) |
| RTC_WKUP | 4 | RTC_WKUP_IRQHandler | Wakeup timer |
| TIM16 | 4 | TIM16_IRQHandler | Kineis TX timeout timer |
| LPUART1 | 5 | LPUART1_IRQHandler | AT commands / console |
| LPTIM1 | 5 | LPTIM1_IRQHandler | UW_DOPPLER low power timer |