# UW_DOPPLER Deep Dive — Sealed Underwater Tracker

This page documents the **UW_DOPPLER** application mode in detail: the autonomous turtle / underwater asset tracker built on `SMD_STDALONE` hardware, sealed for 12-month deployments.

If you only need the AT command reference for setup, see [[AT Commands Reference|4-‐-AT-Commands-Reference]].

---

## Application overview

UW_DOPPLER is an event-driven satellite tracker. It alternates between:

1. **Sampling** the salt-water switch (SWS) to know if the tag is at the surface or submerged
2. **Transmitting** position-encoded frames via the Kineis MAC when at the surface
3. **Deep sleeping** (STOP2 mode) the rest of the time to last 12 months on the primary cell

The MCU is **never powered off** during deployment except by an operator command (`AT+SHUTDOWN`) or the boot-loop guard's 24 h fallback — everything else is RAM-retained STOP2.

```
                ┌──────────────────────┐
                │   BOOT  (s=0)        │  reset_handler -> main()
                └──────────┬───────────┘
                           │
                ┌──────────▼───────────┐
                │ BOOT_DEPLOY_LED (s=1)│  5 s LED blink, gesture probe
                └──────────┬───────────┘
                           │
                ┌──────────▼───────────┐
                │  INIT_MAC (s=2)      │  push KNS_MAC_INIT (BASIC)
                └──────────┬───────────┘
                           │
                ┌──────────▼───────────┐
                │ WAIT_MAC_READY (s=3) │  wait KNS_MAC_OK
                └──────────┬───────────┘
                           │
            ┌──────────────▼──────────────┐
            │      MONITORING (s=4)       │◀─────┐
            │  • SWS task                 │      │
            │  • gesture FSM              │      │  STOP2
            │  • TX scheduler             │      │  wake
            │  • LPM tryAutoCycle         │      │  (RTC or
            └──────┬─────────────┬────────┘      │   reed)
                   │ surface_tx  │ idle           │
                   │             │                │
                   ▼             ▼                │
              ┌────────┐    ┌──────────────┐     │
              │SURF_TX │    │  STOP2       │─────┘
              │ (s=5)  │    │  (~2 µA)     │
              └────┬───┘    └──────────────┘
                   │
                   ▼
            ┌──────────────┐
            │WAIT_TX_DONE  │  (s=6) — MAC TX_DONE / TX_TIMEOUT
            └──────┬───────┘
                   │
                   └──▶ back to MONITORING
```

---

## Low-Power Mode strategy

### Why STOP2 (not STANDBY)

UW_DOPPLER spent its early life on STANDBY+RTC because that's the obvious "deep sleep with RTC wake" choice on STM32WL55. **STANDBY was found broken** on `SMD_STDALONE`:

- Configured 20 s STANDBY actually woke after ~22 ms (boot path only, no real sleep)
- Cold-boot on every wake means MAC re-init ~6 s @ ~10 mA = 0.017 mAh **per wake**
- Reed switch (PB6) is **not a WL55 WKUP pin** → STANDBY can't wake on magnet

The architecture pivoted to **STOP2** (commit `c438371`):

| Property | STANDBY | STOP2 |
|---|---|---|
| Sleep current (spec) | ~2 µA | ~2 µA |
| Wake source | RTC + WKUP1/2/3 only | RTC + **any EXTI** (incl. reed PB6) |
| RAM retention | SRAM2 partial via OPTR | Full (incl. MAC stack) |
| MAC re-init on wake | Required (~6 s) | **Skipped** (continue execution) |
| Wake → MONITORING | ~6 s (cold-boot) | ~10 ms (returns from WFI) |

The STOP2 path lives in `Kineis/App/Managers/MGR_LPM_UW/Src/mgr_lpm_uw.c`:

```c
void MGR_LPM_UW_enterStop2Timed(uint32_t seconds);  // returns on wake
```

It is called from `MGR_LPM_UW_tryAutoCycle()` once per MONITORING idle tick, gated by:

- `duty_cfg.enabled` (set via `AT+DUTYCFG`)
- not in CONFIG gesture mode
- not in the 30 s post-cold-boot magnet-interaction window
- SWS state is known (UNKNOWN samples fall through to `uw_sleep_s` for battery safety)

The auto-cycle picks `uw_sleep_s` underwater, `surf_sleep_s` at the surface.

### SHUTDOWN paths

Three SHUTDOWN entry points remain in MGR_LPM_UW:

- `enterShutdownReed()`: operator end-of-mission power-off, magnet-only wake. The MCU releases its power latch (PB7); if VDD stays up it parks in STOP2 and a new magnet touch (PB6) restarts it. Only builds with `REED_WKUP3_WIRE=1` use a true SHUTDOWN woken by PB3, which is not recommended on the current power-latch hardware.
- `enterShutdownAutoWake(s)` — SHUTDOWN with RTC alarm. Best-effort on STDALONE; the boot-loop guard uses this for the 24 h PERMANENT_OFF fallback.
- `AT+SHUTDOWN[=<wake_s>]` — operator-triggered, persists NVM first.

### Sealed-deployment safety contract

| Code path | Max time offline | Recovery |
|---|---|---|
| STOP2 auto-cycle | `surf_sleep_s` (default 60 s) | RTC alarm |
| STOP2 underwater | `uw_sleep_s` (default 1800 s) | RTC alarm |
| Boot loop ≥ 10 fails → PERMANENT_OFF | 24 h | RTC auto-wake |
| AT+SHUTDOWN=0 (no auto-wake) | until magnet | Reed switch |
| AT+SHUTDOWN=N | N seconds | RTC auto-wake |

**No code path drives the chip into permanent-off without an automatic recovery in ≤ 24 h**, in compliance with the sealed-capsule design rule.

---

## SWS — Salt Water Switch

The SWS detects whether the tag's electrodes are in air or in seawater by measuring an ADC voltage on PA11 (`ADC_IN7`). Source: `Kineis/App/Managers/MGR_SWS/`.

### Calibration & drift

- **Air baseline**: low ADC reading (~50 LSB raw, ~12 LSB after divider) — electrodes in air = high impedance
- **Water baseline**: high ADC reading (~750 LSB) — electrodes shorted by seawater
- **Threshold**: `(air + water) / 2` with ±18 LSB hysteresis
- **EMA recalibration**: 19 % per sample for water, capped at 70 % air-to-water ratio (prevents drift collapse)

### Fault detection

Three fault classes raise `sws_current_fault`:
- `STUCK` — 20 consecutive identical ADC readings
- `OUT_OF_RANGE` — ADC < 5 or > 4090
- `NO_VARIANCE` — variance < 3 LSB² across 30 samples

**Important behaviour change for sealed deployment (commit `e608ae6`)**: when `MGR_SWS_getState()` returns `UNKNOWN` (faulty sensor), `MGR_LPM_UW_tryAutoCycle` now picks `uw_sleep_s` (long) instead of `surf_sleep_s` (short). A broken sensor would otherwise lock the tag into a permanent surf-cycle and exhaust the battery in weeks.

### Persistence

- Live baselines in `.retentionRamNoload` — survive STOP2 *and* cold boot
- Calibration committed to flash NVM via `MGR_NVM_saveCalibDebounced(300)` — at most one write per 5 minutes to bound flash wear
- VBAT loss → baselines reset to defaults; EMA recalibration adapts within ~30 samples

### Known risks for 12-month deployment

| # | Risk | Severity | File:Line |
|---|---|---|---|
| 1 | Biofouling drift past EMA convergence rate | HIGH | mgr_sws.c:354-357 |
| 2 | Fault flag latches without recovery path | CRITICAL | mgr_sws.c:427-455 |
| 3 | Air baseline collapse if deployed underwater | HIGH | mgr_sws.c:801-830 |

A future hardening pass should add a `MGR_SWS_resetFault()` API and a periodic adaptive recalib trigger.

---

## 2-Way magnet gesture FSM

Operators interact with sealed devices via a magnet on the reed switch (PB6). Source: `Kineis/App/Managers/MGR_GESTURE/`.

### Hold phases

| Hold duration | LED feedback | Action on release |
|---|---|---|
| < 3 s | brief WHITE flash | (none — debounce ack only) |
| 3 s – 6 s | BLUE / GREEN fast blink | toggle OPERATIONAL ↔ CONFIG (after confirm tap) |
| ≥ 6 s | RED fast blink | request SHUTDOWN (after confirm tap) |

A second magnet tap inside the 2 s confirmation window commits the action; otherwise the FSM reverts to IDLE.

### Persistence

Mode (OPERATIONAL / CONFIG) is stored in TAMP backup register BKP10R with the `0x47535400` ("GST\0") magic. **At every boot the FSM forces OPERATIONAL** regardless of the saved value — sealed-tag safety: a stuck CONFIG mode would mean no satellite uplink for the entire deployment.

### Stuck-state watchdog (commit `2254de1`)

`MGR_GESTURE_isInteracting()` was returning true forever for any non-IDLE FSM state. The LPM auto-cycle skips STOP2 while interacting is true (to keep the LED feedback visible) — a wedged FSM would have blocked deep sleep forever and drained the 19 Ah battery in ~4 days.

The function now applies a **60 s wall-clock watchdog**: if the FSM has been non-IDLE for more than that, `isInteracting()` returns false so the LPM cycle can proceed. The longest legitimate gesture sequence is ~10 s (hold + confirm + LED), so 60 s leaves a 6× safety margin.

---

## TX scheduler

Source: `Kineis/App/kns_app_uw_doppler.c` (MONITORING TX decision around lines 1670–1900).

### Defaults

| Parameter | Default | Notes |
|---|---|---|
| `tx_initial_interval_s` | 10 | Gap between TXs of a surface burst |
| `tx_growth_percent` | 50 % | Exponential interval growth between TX in a single surface burst |
| `tx_max_interval_s` | 180 | Cap on the growing interval (3 min) |
| `tx_max_count` | 3 | Per-sequence cap; 0 = unlimited (rate limiter still enforces) |
| `tx_jitter_percent` | 10 % | Random +/- applied to each interval |
| `tx_cooldown_s` | 60 | Post-TX quiet time for PERIODIC TXs; the first TX of a re-surface bypasses it |
| `tx_seq_restart_s` | 120 | New sequence (new MC) after this long at surface once the cap is reached |

**Surface event latency:** the first TX of a surface detection is gated only by the
0-500 ms anti-collision offset — measured ~57 ms from SWS transition to MAC push,
~1.1 s to frame-on-air. The only gate that can block it is the rate limiter.

**Dive-side lockout:** after a surface detection the SWS refuses to re-enter
UNDERWATER for `min_surf_s` (default 10 s, `AT+SWSCFG` field 8) — anti wave-splash.

### Rate limiter

`MGR_RATE` enforces by default **20 TX per rolling 3600 s** window (configurable with `AT+RATECFG=<window_s>,<max_tx>`, window 60 s to 7 days, max 256). The ring of timestamps lives in `.retentionRamBss` so it survives STOP2 and software resets — only VBAT loss clears it.

### Backoff on errors

`tx_backoff_arm()` doubles the backoff per consecutive error, capped at 10 minutes. Successful TX resets the counter (`tx_backoff_reset()`).

### LB mode

When VBAT < 2900 mV (entry) the device switches to LB mode: longer interval (60 s vs initial), shorter cap (600 s), max 3 TX per surface event. Exits at VBAT > 3100 mV (200 mV hysteresis).

### Anti-collision

A UID-seeded PRNG draws a random 0-500 ms offset on each surface detection, applied to the first TX. Two tags at the same surface event will not fire simultaneously.

---

## Power budget (12-month sealed deployment) — measured

Bench measurements on the SMD_STDALONE prototype (2026-06-09 session,
DEBUG=0 production build, multimeter on VBAT, JLink disconnected during
measurement):

| Phase | Measured current | Notes |
|---|---|---|
| STOP2 pure (AT+STOPTEST=60) | **3.5 µA** | better than the WL55 spec typical |
| MONITORING idle awake | ~3-5 mA | SWS sampling + main loop |
| Duty cycle AVERAGE (DUTYCFG=8,8,1,300) | **18.3 µA** | 8 s STOP2 + ~30 ms wake per cycle |
| Reed-EXTI wake from STOP2 | < 6 s | magnet detection latency |
| RTC wake from STOP2 | exact | 60 s arming → 60 s wake |

The 3.5 µA STOP2 floor was reached after a layered teardown of every
peripheral that defaulted to "armed" on this board (commit `65141ec`):
SWS analog rail, LED, ADC, VBAT divider, GPIOs to analog, SubGHz radio.
The SubGHz radio alone was responsible for ~625 µA of the original
~630 µA total before that teardown landed.

Realistic 12-month deployment budget (19 Ah Li-SOCl2 primary cell):

| Phase | Time/day | Current | Energy/day |
|---|---|---|---|
| Duty cycle baseline | 86 400 s | 18.3 µA avg | 0.44 mAh |
| Surface MONITORING extra | 1800 s | ~3 mA | 1.5 mAh |
| TX bursts (rate-limited) | 100 × 1 s | 60 mA | 1.7 mAh |
| MAC re-init events | ~30 × 100 ms | 5 mA | 0.04 mAh |
| **Total** | | | **~3.7 mAh/day** |

Annual budget: **3.7 mAh × 365 ≈ 1.35 Ah**, leaving **17.6 Ah margin**
on a 19 Ah cell — comfortable enough that the default sleep durations
could be shortened (better surface-event resolution) without putting
the 12-month target at risk.

---

## TX payload formats (`AT+PAYCFG`)

| Format | Frame |
|---|---|
| 0 (legacy) | 3-bit header `011` + last-position(8) + battery(7) + low-batt(1), zero-padded to the modulation minimum |
| 1 (minimal) | **linkit-v4 F.6 Doppler packet, 24 bits** |

Format 1 bit layout (MSB-first):

| Bits | Field | Encoding |
|---|---|---|
| 0-2 | Type header | `011` (Doppler, type 3) |
| 3-7 | Avg surface episode | minutes, saturates at 31 (replaces the last-position field) |
| 8-14 | Battery | `(mV - 2700) / 20` (stock F.6 offset) |
| 15 | Low battery | 1 = below min TX voltage + margin |
| 16-23 | CRC8 | Argos CRC8 (poly 0x8380 form, init 0, MSB-first) over bits 0..15 |

Average underwater time is intentionally omitted (no room with the CRC) — the
platform derives it from the surface average. The averages come from a sliding
window of 48 x 1 h buckets (`AT+PAYCFG=<fmt>,<window_h>`, `AT+STATS=?` to read).

Per-modulation framing: VLDA4 = 24 bits as-is; LDA2 = 32 bits (24-bit packet +
envelope CRC8 over it at byte 3); LDK = 128 bits zero-padded; LDA2L = 196 bits
with the legacy CRC8 at byte 23.

---

## AT commands cheat-sheet

The full reference is in [[AT Commands Reference|4-‐-AT-Commands-Reference]]; what follows is a UW_DOPPLER-specific summary.

### Deployment & configuration

```
AT+DEPLOY=1                          # enable TX (production)
AT+DUTYCFG=1800,60,1,300             # uw=30min, surf=60s, en=1, shutdown_thr=300s
AT+TXCFG=300,10,1800,0,0,60          # init=300s growth=10% max=30min count=0 jitter=0 cooldown=60s
AT+RATECFG=100,86400                 # 100 TX per 24h
AT+LBCFG=2900,3100,60,600,3          # LB enter/exit 2.9/3.1V, intvl 60s, cap 600s, 3 TX/surface
AT+SAVE                              # persist to NVM flash
```

### Diagnostics

```
AT+STATUS=?      # 15-field runtime snapshot (state, vbat, sws, rate, lb, ...)
AT+SWS=?         # state, raw ADC, baselines, enabled
AT+RATE=?        # rate limiter: count, max, window, blocked, retry_in
AT+STATS=?       # avg UW/surface episode minutes (sliding window)
AT+LPMSTAT=?     # uptime, stop2 time, cycle count, awake duty
AT+TXSTATS=?     # persistent TX counters
AT+PMLOG=?       # post-mortem flash log entries
AT+LOG=?         # event log (SRAM ring)
AT+LOGLVL=0      # TRACE logs (1=INFO default)
AT+DIAG=1        # self-test + LED colour cycle
```

### Validation paths

```
AT+TEST=N           # forced TX burst (1-10), bypasses surface/cooldown gates
AT+RATECLEAR=1      # wipe the TX quota ring (bench)
AT+STOPTEST=N       # enter STOP2 for N seconds, return on RTC or reed EXTI wake
AT+STANDBYTEST=N    # legacy: enter STANDBY for N seconds (known broken on this HW)
AT+SHUTDOWN=N       # power off; N=0 magnet-only wake, N>0 RTC wake (~21-24 uA floor)
AT+RESET=1          # NVIC SystemReset (HOT - chip cold-boots)
```

---

## File map for the UW_DOPPLER stack

| File | Role |
|---|---|
| `Kineis/App/kns_app_uw_doppler.c` | State machine, TX scheduler, LPM client |
| `Kineis/App/Managers/MGR_LPM_UW/Src/mgr_lpm_uw.c` | STOP2 / STANDBY / SHUTDOWN entry points + auto-cycle |
| `Kineis/App/Managers/MGR_SWS/Src/mgr_sws.c` | Salt-water switch driver, calibration, fault detection |
| `Kineis/App/Managers/MGR_GESTURE/Src/mgr_gesture.c` | Magnet 2-way gesture FSM + stuck-state watchdog |
| `Kineis/App/Managers/MGR_REED/Src/mgr_reed.c` | Reed switch EXTI driver (PB6) |
| `Kineis/App/Managers/MGR_RATE/Src/mgr_rate.c` | 24 h rolling-window TX quota |
| `Kineis/App/Managers/MGR_BAT/Src/mgr_bat.c` | VBAT ADC, LB mode |
| `Kineis/App/Managers/MGR_ERR/Src/mgr_err.c` | Crash forensics (HardFault + boot-loop guard) |
| `Kineis/App/Managers/MGR_AT_CMD/Src/mgr_at_cmd_list_uw_doppler.c` | AT command handlers (`UW_DOPPLER`-specific) |

---

## Audit residual risks (snapshot at this revision)

The 12-month deployment audit pass surfaced the following residual risks; track in `docs/reports/MASTER_AUDIT.md` as they get addressed:

| # | Risk | Severity | Owner |
|---|---|---|---|
| 1 | SWS fault flag has no auto-recovery (device locked on broken sensor) | HIGH | next sprint |
| 2 | SWS biofouling drift faster than EMA convergence in brackish water | MEDIUM | needs field data |
| 3 | Reed-EXTI wake from STOP2 caused cold-boot in one HW test (cause TBD) | MEDIUM | needs JLink-disconnected retest |
| 4 | STANDBY path is broken on this PCB — keep `AT+STANDBYTEST` for diagnostic only | LOW | by design |
| 5 | LED gesture feedback may be invisible at depth (passive RGB SMD) | LOW | hardware iteration |

Everything else flagged in the audit pass has either been fixed in commits `486e038`, `e608ae6`, `7017438`, `c438371`, `820f428`, `2254de1` or accepted as design.
