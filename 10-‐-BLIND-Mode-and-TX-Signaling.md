# BLIND Mode & TX Signaling

How the **BLIND MAC profile** works, how TX success/progress is reported to the host over
**UART** and **SPI**, and the **frame handler**. The retransmission engine lives in the closed-source
`libkineis`; this page documents the observable behaviour and the host contract.

---

## MAC profiles: BASIC vs BLIND

Selected at build time with `MAC_PRFL=BASIC|BLIND`. GUI builds can also switch at runtime with `AT+KMAC=<id>[,<ctx>]`, where `<ctx>` is the same 7-byte BLIND config as over SPI, as 14 hex characters (e.g. `AT+KMAC=2,04013C00000000` = `retx_nb` 4, 1 message, 60 s). UW_DOPPLER builds refuse `AT+KMAC=2` with `+ERROR=1001`.

| | BASIC | BLIND |
|---|---|---|
| Who paces the retransmissions | **the host/app** (one TX per request) | **the MAC** (one request → whole retx burst) |
| Config | — | `retx_nb` copies, `retx_period_s` apart |
| `TX_DONE` notifications | **one per frame** | **one for the whole sequence** |
| Per-retransmission progress | yes (one result per frame) | **no** (MAC transmits the burst silently) |

- **Apps:** `STDLN`, `GUI`, `DOPPLER` accept BASIC or BLIND. **`UW_DOPPLER` is BASIC-only** (it runs its
  own surface-driven TX scheduler; a compile-time `#error` blocks BLIND).
- **BLIND sequence seen by the host:** an accept ack, then — after all `retx_nb` copies have been sent
  over `retx_nb × retx_period_s` seconds — a **single** `TX_DONE` (or a timeout/abort). If you need
  per-frame progress, use BASIC.

---

## TX success signaling — UART (AT)

TX result line (see [[AT Commands Reference|4-‐-AT-Commands-Reference]] → `AT+TX`):

```
+TX=<status>,<data>,<hdlr>
```

- `<status>`: `0` = success, non-zero = error (e.g. timeout / RF error).
- `<data>`: transmitted payload echoed as hex, including the zero padding added to reach the modulation frame size (e.g. LDA2: multiple of 4 bytes).
- `<hdlr>`: signed 16-bit **frame handler** (decimal), **appended at the END**. `-1` if none.
- Accept reply is `+OK` — there is **no** `+HDLR=` line.

Failures: `+TX=<err>,<data>,<hdlr>`, plus `+RFABORT=0` on abort and the `+TXACK=` path for mail-request
UL-ACK.

---

## TX success signaling — SPI

SPI is **poll-based** (the master clocks a fixed length per command):

1. Push the TX (`CMD_WRITE_TX_*`).
2. Poll `CMD_MAC_STATUS` (0x03): `MAC_TX_IN_PROGRESS` → `MAC_TX_DONE` (or `MAC_TX_TIMEOUT` / `MAC_ERROR`).
   Terminal statuses are **latched** until read (survives a missed poll / SPI desync).
3. Read the **frame handler** with `CMD_READ_TX_HDLR` (**0x40**) → `int16` little-endian, `-1` if none.

`CMD_READ_TX_HDLR` is a **separate command** so the `MAC_STATUS` response stays 2 bytes — existing
masters that never send `0x40` are unaffected (`SPICMD_MAX_COUNT` bumped `0x40`→`0x41`, no existing
opcode shifted; `spicmd_version` → v1.0.0). The handler is also refreshed on the accept reply
(`KNS_MAC_OK`), so a master may read it right after pushing the TX, before `TX_DONE`.

**Configuring BLIND over SPI (v1.0.0):** `CMD_WRITE_KMAC` (0x10) now accepts the profile config in the
**A+ frame payload**: `DATA = [profile_id][7-byte ctx]` (`KNS_MAC_BLIND_usrCfg_t`, packed little-endian:
`retx_nb` i8 ≥ 1, `nb_parrallel_msg` u8, `retx_period_s` u32 LE, `per_offset` i8). The copy is
triple-gated — profile id must be BLIND, the frame must be **A+** (in legacy mode the received size is
the raw DMA clock count, so bus padding could be mistaken for a config), and the full 7 ctx bytes must
be present. Any other case (BASIC/NONE, legacy master, id-only payload) keeps `blindCfg = {0}` —
byte-identical to the previous firmware. Verify with `CMD_READ_KMAC` (0x0E), which echoes id + ctx.

BLIND over SPI (GUI/STDLN SPI builds): same one-`TX_DONE`-per-sequence semantics as UART; no per-retx
granularity.

---

## The frame handler (`frm_hdlr`)

The ticket ID the Kineis stack assigns to a submitted frame in its TX FIFO. It lets a host correlate an
async TX result to the exact message it submitted — useful when several messages are queued. This
firmware enforces a **depth-1** FIFO (host waits for the result before the next TX), so the handler is
mainly an identifier/echo.

---

## Divergence from the Kineis KIM reference (important)

| | KIM / `krd_fw` v11.1.0 | This firmware |
|---|---|---|
| Accept | `+HDLR=<hdlr>` then `+OK` | `+OK` only (no `+HDLR`) |
| TX result | `+TX=<hdlr>,<status>,<data>` (handler **first**) | `+TX=<status>,<data>,<hdlr>` (handler **last**) |
| SPI handler | (n/a here) | separate `CMD_READ_TX_HDLR` (0x40); `MAC_STATUS` unchanged |
| FIFO lookup | by handler (multi-message) | head-of-FIFO (depth 1) |

The handler is placed **last** (and `+HDLR` omitted) **deliberately, to preserve backward compatibility**
with existing hosts: `<status>` and `<data>` keep their positions. A host written for the KIM format
(handler first) is **not** wire-compatible with this firmware, and vice-versa.
