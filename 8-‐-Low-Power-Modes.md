# Low Power Modes (LPM)

The STM32WL55 low-power modes exposed by the firmware, how to select/force them
with `AT+LPM`, measured current, and the practical difference between STANDBY and
SHUTDOWN.

> For the autonomous underwater tracker, the deployment deep-sleep is **STOP2**,
> not the modes below — see [[UW_DOPPLER Deep Dive|7-‐-UW_DOPPLER-Deep-Dive]].
> STANDBY/SHUTDOWN here are the forced modes of the shared GUI/host path.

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
> (not `0x04`). `0x03` is not a valid single mode — it is silently ignored.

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
end-of-mission state. The critical state (current LPM mode) survives in a **backup
register**, not SRAM, so STANDBY's SRAM retention is not functionally exploited
here either.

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
| `AT+LPM?` | returns `+LPM=0x<bitmap>` (or `+LPM=0x<bitmap>,0x<forced>` if a force is active) |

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
AT+LPM=0x0F,0x04     ← force STANDBY (allow up to STANDBY)
+OK

AT+LPM=0x0F,0x08     ← force SHUTDOWN
+OK

AT+LPM=0x02,0x00     ← allow up to STOP, clear force
+OK

AT+LPM?
+LPM=0x0F,0x04
+OK
```

**Pitfalls:**

- **Decimal not accepted:** `AT+LPM=4` → `+ERROR=1200`. Use `0x04`.
- **Invalid forced value silently ignored:** e.g. `0x03` is not a single mode, so
  the previous forced mode stays in effect (this is what made an early test read
  "STANDBY = STOP = 700 µA"). Use only `0x00` / `0x01` / `0x02` / `0x04` / `0x08`.
- **Hold WKUP3/PB3 LOW before forcing STANDBY/SHUTDOWN.** Enabling EWUP3 disables
  PB3's internal pull, so a floating PB3 can trigger an immediate false wake →
  cold boot → high current.
- **Bitmap is RAM-only:** re-send after every boot to change it from the
  compile-time (`LPM=` flag) default.
