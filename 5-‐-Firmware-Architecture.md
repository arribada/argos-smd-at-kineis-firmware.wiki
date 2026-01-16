This page describes the internal architecture of the Argos SMD AT Kineis Firmware.

---

## Overview

The firmware follows a layered architecture with clear separation between application, protocol stack, and hardware abstraction layers.

```
┌─────────────────────────────────────────────────────────┐
│           Application Layer                             │
│    (AT Command Parser / Standalone App)                 │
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
│    (NVM, AES, Timer, Misc)                              │
├─────────────────────────────────────────────────────────┤
│              STM32 HAL                                  │
│    (GPIO, SPI, UART, RTC, SubGHz Radio)                 │
├─────────────────────────────────────────────────────────┤
│              Hardware                                   │
│    (STM32WL55 + GR5504 PA)                              │
└─────────────────────────────────────────────────────────┘
```

---

### Communication Flow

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

### Queue System

Two main queues for inter-layer communication:

| Queue | Direction | Purpose |
|-------|-----------|---------|
| `KNS_Q_DL_APP2MAC` | App → MAC | Commands (send data, init profile, etc.) |
| `KNS_Q_UL_MAC2APP` | MAC → App | Events (TX done, errors, etc.) |
## Project Structure

```
argos-smd-at-kineis-firmware/
├── Core/
│   ├── Inc/                    # STM32 HAL headers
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
│   │   │   └── MGR_SPI_CMD/    # SPI command parser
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

**AT Command Mode (GUI)**

The AT command parser handles UART communication with the host:

- Receives commands via UART
- Parses command syntax
- Calls appropriate Kineis stack functions
- Returns responses to host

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

**mcu_aes.c / mcu_aes.h**

AES-128-CBC encryption:
- `MCU_AES_init()` - Initialize with key
- `MCU_AES_encrypt()` - Encrypt data
- `MCU_AES_decrypt()` - Decrypt data

**mcu_tim.c / mcu_tim.h**

Timer management:
- `MCU_TIM_init()` - Initialize timer
- `MCU_TIM_start()` - Start timer
- `MCU_TIM_stop()` - Stop timer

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
- `KNS_MAC_START_PROFILE` - Start MAC profile
- `KNS_MAC_STOP_PROFILE` - Stop MAC profile

**MAC to Application (MAC2APP):**
- `KNS_MAC_TX_DONE` - Transmission complete
- `KNS_MAC_TX_FAILED` - Transmission failed
- `KNS_MAC_PROFILE_STOPPED` - Profile stopped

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
| Application | Low | AT commands / User app |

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

## RF Architecture

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ STM32WL55   │    │   GR5504    │    │   Antenna   │
│ SubGHz Radio│───►│ PA (26 dBm) │───►│   401 MHz   │
└─────────────┘    └─────────────┘    └─────────────┘
```

### RF Specifications

| Parameter | Value |
|-----------|-------|
| Frequency | 401 MHz (Argos) |
| Max Power | +26 dBm |
| Modulations | LDA2, LDK, VLDA4 |
| Certification | CLS/CNES |

---

## Interrupt Handling

| IRQ | Priority | Handler | Description |
|-----|----------|---------|-------------|
| SubGHz_Radio | 0 (highest) | Radio_IRQHandler | RF events |
| RTC_WKUP | 1 | RTC_WKUP_IRQHandler | Wakeup timer |
| USART2 | 2 | USART2_IRQHandler | AT commands |
| LPTIM1 | 3 | LPTIM1_IRQHandler | Stack timer |


## Power Amplifier Control
The Argos SMD module uses an external GR5504 Power Amplifier controlled via GPIO pins.

### Pin Configuration

| Pin | Port | Function | Description |
|-----|------|----------|-------------|
| `PA_PSU_EN` | PC0 | Enable | Power supply enable for PA |
| `PA_PSU_SEL` | PC1 | Select | Voltage selection (3.3V/5V) |

### Control Sequence

**Power ON sequence** (in `mcu_misc.c`):
```c
// 1. Set voltage selection HIGH (3.3V mode)
HAL_GPIO_WritePin(PA_PSU_SEL_GPIO_Port, PA_PSU_SEL_Pin, GPIO_PIN_SET);
DELAY_MS(10);

// 2. Enable PA power supply
HAL_GPIO_WritePin(PA_PSU_EN_GPIO_Port, PA_PSU_EN_Pin, GPIO_PIN_SET);
DELAY_MS(MCU_PA_BOOTDELAY_MS);  // Wait for PA to stabilize
Power OFF sequence:


// 1. Disable PA
HAL_GPIO_WritePin(PA_PSU_EN_GPIO_Port, PA_PSU_EN_Pin, GPIO_PIN_RESET);

// 2. Set pins to analog mode (low power)
GPIO_InitStruct.Mode = GPIO_MODE_ANALOG;