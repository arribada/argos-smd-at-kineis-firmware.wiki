# Low Power Modes (LPM)

The STM32WL55 low-power modes exposed by the firmware, how to select/force them
with `AT+LPM`, how the host wakes the module, measured current, and the practical
difference between STANDBY and SHUTDOWN.

> **Firmware version:** this page describes the **v2** firmware. The forced mode
> (`AT+LPM=0x<bitmap>,0x<forced>`, 2-byte SPI `WRITE_LPM`) does not exist on the
> `main` branch, which also builds with `LPM=SLEEP` by default. The v2 default
> build (`LPM=SHUTDOWN`) boots with the allowed bitmap `0x0F`.

> For the autonomous underwater tracker, the deployment deep-sleep is **STOP2**,
> not the modes below — see [[UW_DOPPLER Deep Dive|7-‐-UW_DOPPLER-Deep-Dive]].
> On the GUI/host path the module reaches STANDBY at rest with the default bitmap;
> SHUTDOWN (or a specific shallower mode) requires a forced mode.

---

## Mode bitmap

LPM is modelled as a **bitmap** (`enum MgrLpm_LPM_t`), not a sequential index:

| Mode | Value | STM32 mode | Exit | RAM | Radio teardown |
|------|-------|------------|------|-----|:--------------:|
| NONE | `0x00` | Run | — | kept | no |
| SLEEP | `0x01` | Sleep (WFI) | resume | kept | no |
| STOP | `0x02` | Stop2 | resume | kept | no |
| STANDBY | `0x04` | Standby | reset (cold boot) | SRAM2 retained | yes |
| SHUTDOWN | `0x08` | Shutdown | reset (cold boot) | all lost | yes |

> **Watch the encoding:** STANDBY is `0x04` (not `0x03`), SHUTDOWN is `0x08`
> (not `0x04`). As an **allowed bitmap** any combination is valid (`0x03` = SLEEP + STOP).
> As a **forced mode** only a single value (`0x00`, `0x01`, `0x02`, `0x04`, `0x08`) is
> accepted; anything else, such as `0x03`, is silently ignored.

---

## Wake-up sequence (host side)

Applies to the v2 firmware (GUI application, UART or SPI) on a bare module or a carrier board.

The module uses **pad P23 (PB3, WKUP3)** as a level "stay awake" input:

- A **rising edge** on PB3 wakes the module from STANDBY or SHUTDOWN. The exit is a cold boot. No AT command is needed to wake it.
- **While PB3 is HIGH** and the allowed bitmap includes STANDBY or SHUTDOWN, the firmware enters no low power mode at all (not even SLEEP or STOP). With a bitmap limited to SLEEP/STOP (e.g. `0x03`), PB3 is ignored.
- **When PB3 is LOW** and nothing is pending (no AT command in the queue, no Kineis event, no radio operation), the module goes to sleep about 50 ms later (STANDBY at rest with the default bitmap).
- There is no minimum pulse width, but a short pulse is useless: if PB3 is already LOW when the boot finishes, the module goes straight back to sleep.
- No other pad can wake the module from STANDBY/SHUTDOWN: P0 (PB13) and P1 (PB9) are plain GPIOs, not WKUP pins.

**Hardware rules**

- Drive PB3 from a host GPIO and keep it at a defined level at all times: driven LOW, or a 10 kOhm pull-down. Never leave it floating: when WKUP3 is armed the internal pull is disabled, and a floating pin causes false wakes (cold boot, high average current).
- PB3 is shared with SWO. Do not attach an SWO trace probe during low-power tests.
- NRST (pad P35) also wakes the module. The RTC wakes it only if the MAC has armed a timer (for example BLIND periodic retransmissions); the default `MAC_PRFL=BASIC` build arms none at rest.

**Host sequence (UART)**

1. Idle: PB3 LOW, module asleep.
2. Drive PB3 HIGH.
3. Wait 100 ms, or poll `AT+PING=?` until `+OK`.
4. If you use a forced mode, a non-default MAC profile or a non-default TCXO warm-up, send them again now (`AT+LPM=0x<bitmap>,0x<forced>`, `AT+KMAC`, `AT+TCXO_WU`): they do not survive the wake.
5. Send your commands and wait for the result, for example the `+TX=<status>,<data>,<hdlr>` line after `AT+TX`.
6. Drive PB3 LOW. The module goes back to sleep about 50 ms later.

```
(PB3 LOW -> HIGH, wait 100 ms)
AT+PING=?
+OK
AT+TX=0123456789ABCDEF
+OK
+TX=0,0123456789ABCDEF,<hdlr>
(PB3 HIGH -> LOW)
```

**UART builds:** in SLEEP or STOP, an incoming UART character wakes the module (verified on the GUI application), the wake-up pin is not needed.

**Firmware v2 default build (`LPM=SHUTDOWN`, allowed bitmap `0x0F`):** deep sleep is allowed by default. If PB3 is LOW or not connected, the module enters STANDBY about 50 ms after it becomes idle and no longer answers on the UART until a rising edge on PB3. If the host does not drive PB3, keep it HIGH, or send `AT+LPM=0x03` after each power-on or reset (while PB3 is HIGH), or build with `LPM=STOP`. The `main` branch (default `LPM=SLEEP`) is not affected.

**SPI builds:** same PB3 rule for STANDBY/SHUTDOWN. If STOP is allowed, the NSS (PA15, pad P24) falling edge wakes the module from STOP; the first transaction after that wake may be lost, so retry it. A short grace period then keeps the module awake so the host can finish multi-phase transactions.

**Reference implementation:** `linkit-v4-core` (`smd_sat.cpp`) raises WKUP before powering the module, raises it with a 50 ms delay before each exchange, and drops it only when the configured LPM allows STANDBY/SHUTDOWN and no packet is pending. The Zephyr driver exposes `argos_smd_wakeup_enable()` / `argos_smd_wakeup_disable()` with a `wakeup-gpios` property.

### What is retained after wake

| Item | After STOP wake | After STANDBY wake | After SHUTDOWN wake or power-on |
|------|-----------------|--------------------|---------------------------------------|
| Allowed bitmap (`AT+LPM=0x<bitmap>`, SPI `WRITE_LPM` byte 1) | kept | **kept** (SRAM2) | **reset** to the build default (`0x0F` for `LPM=SHUTDOWN`) |
| Forced mode (`AT+LPM=0x<bitmap>,0x<forced>`, SPI `WRITE_LPM` byte 2) | kept | **cleared** | **cleared** |
| MAC profile (`AT+KMAC`) | kept | re-initialised with the build default (`MAC_PRFL`): the firmware sends a MAC init on every boot | re-initialised with the build default |
| ID, ADDR, SECKEY, radio configuration, MC | flash | flash | flash |
| TCXO warm-up (`AT+TCXO_WU`) | kept | back to 2000 ms (cold boot) | back to 2000 ms |

After an NRST reset, SRAM2 is preserved: the allowed bitmap is kept, unless the module had not entered any low power mode since the previous boot or the last mode was SHUTDOWN. The forced mode, MAC profile and TCXO warm-up are reset as after a STANDBY wake.

Practical rule: if your host relies on a forced mode, a non-default MAC profile, a non-default TCXO warm-up, or a non-default bitmap after a SHUTDOWN wake, re-send `AT+LPM` / `AT+KMAC` / `AT+TCXO_WU` after every wake, before the first TX.

---

## Measured current

SMD_PA board, GUI / UART, FW `_Tx_gui_basic_Pa_Uart` v0.8.1, 60 s window:

| Mode | Code | Current |
|------|------|---------|
| ACTIVE (NONE) | `0x00` | 5.5 mA |
| SLEEP | `0x01` | 2.50 mA |
| STOP | `0x02` | 1.38 mA |
| STANDBY | `0x04` | ~0.93 µA |
| SHUTDOWN | `0x08` | ~0.93 µA |

Notes:

- **Board-dependent.** The figures above are SMD_PA. SMD_STDALONE has a higher
  floor (~21–24 µA) from the Hall sensor + TPS63901 quiescent current on VSYS.
- **STOP stays in the mA range** because the SubGHz radio is **not** torn down in
  STOP — it is a retentive mode that may resume an in-flight TX, so its ~500 µA
  bias network keeps flowing.
- **STANDBY/SHUTDOWN reach sub-µA** because they de-init the SubGHz radio
  (`HAL_SUBGHZ_DeInit`) on entry. The radio is re-armed by `MX_SUBGHZ_Init` on the
  cold-boot exit — no re-pairing needed.

---

## STANDBY vs SHUTDOWN

Both cold-boot (reset) on exit and both reach ~sub-µA in practice. The electrical
difference (SRAM-retention LDO + BOR circuit, a few tens of nA) is below board
leakage, so the two modes **measure the same current**.

| | STANDBY | SHUTDOWN |
|---|---|---|
| Vcore regulator | off | off |
| SRAM | SRAM2 retained | all lost |
| BOR (brown-out reset) | **active** — supply monitored | **off** — not monitored |
| Backup domain (RTC + BKP regs) | retained | retained |
| Wake sources | WKUP3, RTC, IWDG, NRST | WKUP3, RTC, NRST |
| Exit | reset (cold boot) | reset (cold boot) |

**Recommendation:** for a battery device, prefer **STANDBY** — identical current to
SHUTDOWN in practice, but it keeps **BOR** protection (a sagging battery still
triggers a clean reset). Use SHUTDOWN only for a true "everything off"
end-of-mission state. The last entered LPM mode is kept in an RTC **backup
register**; the allowed LPM bitmap and the Kineis MAC context are kept in **SRAM2**,
which survives STANDBY but not SHUTDOWN.

> Keeping the radio powered in STANDBY to "differentiate" it from SHUTDOWN is not
> worth it on this product: it would cost ~500 µA for no gain (this is an
> RTC-scheduled Argos **uplink** tracker — it never wakes on radio RX, and STANDBY
> cold-boots so no radio session survives anyway).

---

## Selecting / forcing a mode — `AT+LPM`

Two forms. **Hex only** — decimal is rejected with `+ERROR=1200`.

| Form | Effect |
|------|--------|
| `AT+LPM=0x<bitmap>` | set the allowed-modes bitmap, clear any forced mode |
| `AT+LPM=0x<bitmap>,0x<forced>` | set the bitmap **and** force a specific mode (`forced=0x00` clears) |
| `AT+LPM=?` | returns `+LPM=0x<bitmap>` (or `+LPM=0x<bitmap>,0x<forced>` if a force is active), hex without leading zero, e.g. `+LPM=0xF,0x4` |

**Why a forced mode is needed:** the Kineis MAC keeps its context alive
(`keepKnsCtxt=1`) after init, so at rest the LPM client requests STANDBY. To
deterministically reach a chosen mode (e.g. for a current measurement), you must
force it.

**Safety net:** if a radio operation is in progress (modem on, TX/RX/sat-detect
timer running), a forced deep mode is automatically **downgraded to SLEEP** so the
operation's timers and SRAM context survive. The forced mode applies once the
radio goes idle.

**Examples:**

```
AT+LPM=0x0F,0x04     ← allow all modes, force STANDBY
+OK

AT+LPM=0x0F,0x08     ← allow all modes, force SHUTDOWN
+OK

AT+LPM=0x03,0x00     ← allow SLEEP and STOP only, clear force
+OK

AT+LPM=?
+LPM=0x3
+OK
```

The forced mode is also clipped by the allowed bitmap: `AT+LPM=0x03,0x04` ends in STOP, not STANDBY. Always include the forced mode bit in the bitmap.

**Pitfalls:**

- **Decimal not accepted:** `AT+LPM=4` → `+ERROR=1200`. Use `0x04`.
- **Invalid forced value silently ignored:** e.g. `0x03` is not a single mode, so
  the previous forced mode stays in effect (this is what made an early test read
  "STANDBY = STOP = 700 µA"). Use only `0x00` / `0x01` / `0x02` / `0x04` / `0x08`.
- **Hold WKUP3/PB3 LOW before forcing STANDBY/SHUTDOWN.** Enabling EWUP3 disables
  PB3's internal pull, so a floating PB3 can trigger an immediate false wake →
  cold boot → high current.
- **Retention:** the allowed bitmap survives a STANDBY wake (SRAM2) but returns to
  the compile-time (`LPM=` flag) default after a SHUTDOWN wake or power-on (it is normally kept after NRST).
  The forced mode is lost after any STANDBY or SHUTDOWN wake. Re-send `AT+LPM`
  after each wake if you depend on either. See "What is retained after wake".
- **PB3 HIGH blocks all low power modes:** while PB3 is HIGH and the allowed bitmap
  includes STANDBY or SHUTDOWN, no low power mode is entered (not even SLEEP or STOP,
  forced or not). Drop PB3 LOW when the host is done.
- **Idle delay:** with STANDBY or SHUTDOWN allowed, the firmware waits 50 ms before
  every low power entry (SLEEP and STOP included).

---

## Known firmware gaps (v2, commit 1fc8e0e)

Differences between the code and its own comments or expected behaviour, found while checking this page. They do not change the host procedure above.

| Area | What the code does | Impact |
|------|--------------------|--------|
| TX timeout timer in SLEEP (GUI, STDLN, DOPPLER builds) | `LPM_SystemClockConfig()` clears every `RCC_*SMENR` register and re-enables the TIM16 sleep clock only for `APP=UW_DOPPLER` (`Kineis/Lpm/Src/lpm.c`). The MAC requests SLEEP during a transmission precisely so that TIM16 (TX timeout) keeps counting. | In the other builds the TX timeout timer does not count while the MCU sleeps during a transmission. Normal transmissions end on the radio interrupt; only the timeout safety net is affected. Not observed on hardware. |
| Wake-up pin comments | The comments of `LPM_configWakeUpPins()` still describe "WKUP2 (PC13, user button) falling edge". | Comment only: the code arms `PWR_WAKEUP_PIN3_HIGH` (PB3 rising edge). Trust the code and this page. |
| PB3 pull in STANDBY/SHUTDOWN | Before entering STANDBY or SHUTDOWN the firmware applies a PWR pull-down on PB3, while the STANDBY comment says enabling WKUP3 overrides it. | Whether the pull-down stays active is decided by the silicon, not the firmware. Keep the external pull-down or a driven LOW level (see Hardware rules). |
| SRAM2 retention comment (`Core/Src/main.c`) | The comment "RAM2 retention across fault resets is currently OFF" only applies when the last recorded low power mode is NONE. After SLEEP, STOP or STANDBY, SRAM2 is kept across resets. | Comment only. The retention table above describes the real behaviour. |
| MAC profile after a wake | `KNS_APP_gui_init()` sends a MAC init with the build profile (`MAC_PRFL`) on every boot, including after a STANDBY wake. | A profile selected with `AT+KMAC` must be re-sent after each STANDBY/SHUTDOWN wake. |
