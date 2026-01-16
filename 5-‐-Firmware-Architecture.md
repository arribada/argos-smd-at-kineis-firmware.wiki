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

- **Baud rate:** 9600 bps, 8N1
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
| MOSI | PA7 | Master Out Slave In |
| MISO | PA6 | Master In Slave Out |
| SCK | PA5 | Serial Clock |
| NSS | PA4 | Chip Select (active low) |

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
│   ├── Inc/                    # STM32 HAL headers
│   │   └── main.h              # Pin definitions (PA_PSU_*, etc.)
│   ├── Src/
│   │   ├── main.c              # Application entry point
│   │   ├── gpio.c              # GPIO configuration
│   │   ├── spi.c               # SPI peripheral init
│   │   ├── usart.c             # UART peripheral init
│   │   └── stm32wlxx_it.c      # Interrupt handlers
│   └── Startup/
├── Kineis/
│   ├── App/
│   │   ├── kns_app.c           # Main application (GUI/Standalone)
│   │   ├── kns_app.h
│   │   ├── Managers/
│   │   │   ├── MGR_AT_CMD/     # AT command parser (UART)
│   │   │   │   └── Src/
│   │   │   │       ├── mgr_at_cmd.c
│   │   │   │       ├── mgr_at_cmd_list.c
│   │   │   │       ├── mgr_at_cmd_list_general.c
│   │   │   │       ├── mgr_at_cmd_list_user_data.c
│   │   │   │       ├── mgr_at_cmd_list_mac.c
│   │   │   │       └── mgr_at_cmd_list_certif.c
│   │   │   └── MGR_SPI_CMD/    # SPI command parser
│   │   │       └── Src/
│   │   │           ├── mgr_spi_cmd.c
│   │   │           ├── mgr_spi_cmd_list.c
│   │   │           └── mgr_spi_cmd_list_*.c
│   │   ├── Mcu/
│   │   │   └── Src/
│   │   │       └── mcu_spi_driver.c  # SPI slave driver
│   │   └── Kineis_os/
│   │       ├── KNS_OS/         # Cooperative scheduler
│   │       └── KNS_Q/          # Queue management
│   ├── Extdep/
│   │   ├── Conf/
│   │   │   ├── kineis_sw_conf.h    # Error codes, config
│   │   │   ├── kns_assert.h
│   │   │   └── kns_q_conf.h
│   │   └── Mcu/
│   │       └── Src/
│   │           ├── mcu_misc.c      # PA control, TCXO
│   │           ├── mcu_nvm.c       # Flash/NVM operations
│   │           ├── mcu_aes.c       # AES encryption
│   │           └── mcu_tim.c       # Timer wrappers
│   ├── Lib/
│   │   ├── libkineis.a         # Pre-compiled Kineis stack
│   │   ├── kns_mac.h           # MAC layer API
│   │   ├── kns_rf.h            # RF layer API
│   │   ├── kns_types.h         # Common types
│   │   └── kns_cfg.h           # Configuration API
│   └── Lpm/
│       └── Src/
│           └── lpm.c           # Low power manager
├── Drivers/
│   ├── CMSIS/
│   └── STM32WLxx_HAL_Driver/
├── Makefile
└── STM32WL55JCIX_FLASH.ld      # Linker script
```

---

## Layer Descriptions

### Application Layer

**AT Command Mode (UART - `COMM=UART`)**

The AT command parser handles UART communication with the host:

- Receives commands via UART (9600 baud)
- Parses command syntax (AT+CMD=params or AT+CMD?)
- Calls appropriate Kineis stack functions
- Returns responses to host (+OK, +ERROR=code, +CMD=value)

**SPI Command Mode (`COMM=SPI`)**

The SPI command parser handles binary communication:

- Receives commands via SPI slave interface
- Parses binary command/parameter format
- Supports same functionality as AT commands
- Returns binary status and data responses

**Standalone Mode**

Autonomous operation without host:

- Collects sensor data
- Schedules transmissions
- Manages power modes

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

The firmware supports two hardware variants controlled by the `KRD_BOARD` variable:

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

**Power OFF Sequence**:

```c
// 1. Disable PA power
HAL_GPIO_WritePin(PA_PSU_EN_GPIO_Port, PA_PSU_EN_Pin, GPIO_PIN_RESET);
HAL_GPIO_WritePin(PA_PSU_SEL_GPIO_Port, PA_PSU_SEL_Pin, GPIO_PIN_RESET);

// 2. Set pins to analog mode (minimal power consumption)
GPIO_InitStruct.Mode = GPIO_MODE_ANALOG;
HAL_GPIO_Init(PA_PSU_EN_GPIO_Port, &GPIO_InitStruct);
HAL_GPIO_Init(PA_PSU_SEL_GPIO_Port, &GPIO_InitStruct);
```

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
| Code | 0x08000000 | ~200 KB | Application + Stack |
| Config | 0x08038000 | 32 KB | User configuration |

### RAM (64 KB total)

| Region | Address | Size | Description |
|--------|---------|------|-------------|
| RAM1 | 0x20000000 | 32 KB | Main RAM |
| RAM2 | 0x20008000 | 32 KB | Backup SRAM (retention) |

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
| STOP | Stop | Retained | Stopped | EXTI, RTC |
| STANDBY | Off | RAM2 only | Off | PB3, RTC |
| SHUTDOWN | Off | Lost | Off | PB3, RTC |

---

## Interrupt Handling

| IRQ | Priority | Handler | Description |
|-----|----------|---------|-------------|
| SubGHz_Radio | 0 (highest) | Radio_IRQHandler | RF events |
| RTC_WKUP | 1 | RTC_WKUP_IRQHandler | Wakeup timer |
| USART2 | 2 | USART2_IRQHandler | AT commands (UART mode) |
| SPI1 | 2 | SPI1_IRQHandler | SPI commands (SPI mode) |
| LPTIM1 | 3 | LPTIM1_IRQHandler | Stack timer |