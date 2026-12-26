# CDVD and SCEX protocol notes for Open-DMS

This is a **behavioral specification** reconstructed from the archived DMS3 FPGA RTL (`fpga/DMS3.vhd`, revision 0x39) and the Crystal Chip R34 source, for a clean-room RP2040/RP2350 implementation. It intentionally does not reproduce RTL code or the 96-byte authentication table. Treat every timing/edge statement as a hypothesis to verify with a logic analyzer on a real V7/V8 before driving the bus.

Sources for comparison:

- `Gadorach/dms3-firmware-analysis`, `fpga/DMS3.vhd`:
  - CDVD synchronizers and master FSM: lines ~847-1105
  - CD, DVD, book-type and auth FSMs: lines ~1106-1235
  - auth table (`auth_rom`): lines 1236-1380
  - pattern matchers: lines 1382-1648
  - SCEX generator / PSX signature detector: lines 1660-1889, 2135-2214
- `saildot4k/Crystal-Chip-R34-v6`: `SRC/CCHW.S` (control bit definitions) and `SRC/OSDPAY.S` (when the PS2-side software enables which block).

## 1. Signals and sampling

| Signal | Direction at MCU | Description |
|---|---|---|
| `CDVD_D[7:0]` | bidirectional | 8-bit parallel DSP bus. Idle high-Z as seen by the patcher. |
| `CDVD_STB` (`/STB`) | input | Byte strobe, active-low pulse. DMS3 samples data and advances state on the **rising edge**. |
| `EJECT` | input | Tray state, active low (0 = ejecting/open, 1 = loaded/closed). Used for SCEX regeneration. |
| `SCEX` | output / Hi-Z | PS1 authentication carrier, driven push-pull while active, high-Z otherwise. |

DMS3 synchronizes `/STB` through four IOP clock stages and detects a rising edge when the synchronizer reaches `0001`. Data is delayed separately before comparison. This means:

- The MCU should treat each `/STB` low pulse as one byte transfer.
- The patcher must know the byte value **before** the rising edge that ends the low pulse (the PS2 samples data on that edge).
- To replace a byte, the MCU must drive `CDVD_D` and data direction during the low pulse **preceding** the target rising edge, and release after that rising edge. It must never drive while the DSP is still driving the same byte.
- Verify on hardware whether data is stable before the edge and how long the low pulse is. Do not assume the IOP clock rate equals the byte rate.

A byte "seen on the bus" below means the value sampled at a `/STB` rising edge while the MCU is not driving. A "drive" event means the MCU drives the replacement value during the next low pulse so that it is sampled at the following rising edge, then releases.

## 2. Mode controls

DMS3 uses a 2-bit mode set by EELOAD:

| Mode | CDVD patcher (`mode(1)`) | SCEX (`mode(1)`/`mode(0)` gating) | Intended use |
|---|---|---|---|
| `00` | off | off | DVD mode / passive |
| `01` | off | on | PS1 boot |
| `10` | on | off | PS2 boot (DMS3 writes `6`) |
| `11` | on | on | unused by 2.4b7, supported by RTL |

The CDVD patcher is held in reset unless `reset_n=1`, `eject=1`, and CDVD patching is enabled. This matters: when the tray is open (`eject=0`), the patcher resets and stops driving.

Open-DMS should expose separate enable bits (`cdvd_auth`, `cdvd_book`, `scex`) plus `region`, rather than copying the raw 2-bit encoding.

Region encoding in the DMS3 CDVD/SCEX logic:

| Region | Bits (`region[1:0]`) | ROMVER character |
|---|---|---|
| Japan (`SCEI`) | `00` | `I` |
| USA (`SCEA`) | `01` | `A` |
| Europe (`SCEE`) | `10` | `E` |
| undefined | `11` | — |

Crystal Chip derives the same region from the ROMVER byte at `0x1FC8FF52` and sets SCEX region bits `CDVD_SCEI=0`, `CDVD_SCEA=1`, `CDVD_SCEE=2`.

## 3. Byte pattern detectors

The DMS3 matchers are simple **non-overlapping, reset-on-mismatch** sequence detectors clocked on each `/STB` rising edge. They continuously scan in the relevant state.

| Detector | Pattern | Used by |
|---|---|---|
| `034401` | `03 44 01` | master: start of disc-auth flow, with book type |
| `00c2` | `00 C2` | master: second auth-flow marker |
| `faffff` | `FA FF FF` | master: three occurrences before each auth table sequence |
| `4100` | `41 00` **or** `61 00` (`0x41`/`0x61` then `00`) | CD patcher trigger |
| `10f7` | `10 F7` **or** `10 03` | DVD patcher trigger (second pair is a "50k tweak") |
| `01000c0a` | `01 00 0C 0A` | book-type pattern A |
| `0a01e00c` | `0A 01 E0 0C` | book-type pattern B |

Pattern matches are single-cycle events. The master's `034401` and `00c2` detectors run continuously while CDVD patching is active; the `FA FF FF` detector runs continuously as well, but the master only consumes it in states `0101`, `0110`, `0111`.

## 4. Master state machine

Reset state: `0000`, `round=0`. All transitions happen on `/STB` rising edges unless noted.

| State | Action / wait | Next |
|---|---|---|
| `0000` | Assert book-type watcher. Wait for `03 44 01` match. | `0001` on match |
| `0001` | Wait for `00 C2` match. | `0010` on match |
| `0010` | If `round=1`: skip CD/DVD detection and go to `0101`. Otherwise, on the next strobe sample the byte: `1E` = DVD, anything else = CD; pulse the corresponding kick. | `0011` |
| `0011` | One-cycle pipeline delay. | `0100` |
| `0100` | Wait for CD or DVD patcher to acknowledge (`cd_ack` / `dvd_ack`). | `0101` on ack |
| `0101` | Wait for first `FA FF FF` match. | `0110` |
| `0110` | Wait for second `FA FF FF` match. | `0111` |
| `0111` | Wait for third `FA FF FF` match. | `1000` |
| `1000` | Kick authentication patcher; set `auth_active`. | `1001` |
| `1001` | Pipeline delay. | `1010` |
| `1010` | Wait until authentication patcher becomes inactive (16 bytes clocked out). Then set `round=1`. | `0000` |

Consequences:

- The master runs **two rounds** of authentication: round 0 after the first `03 44 01 / 00 C2` sequence, then (after auth finishes) it waits for a new `03 44 01` and `00 C2`, sees `round=1` in state `0010`, skips CD/DVD patching, and after three more `FA FF FF` matches clocks out round 1. Then it loops forever.
- The CD/DVD patcher only acknowledges if the replacement byte produces the expected confirmation byte (`21` for CD, `23` for DVD). If it does not, that patcher restarts its own pattern search and the master waits in `0100`; no auth sequence is started.
- Book-type matching happens in parallel with all of this whenever the master is in `0000` (`bt_active=1`). It is not active in other master states.

## 5. Book-type patcher

Always active while master is in state `0000`.

| Book-type state | Action | Next |
|---|---|---|
| `00` | If pattern `01 00 0C 0A` matches -> state `10`; if pattern `0A 01 E0 0C` matches -> state `01`. | `01` or `10` |
| `01` | Wait for one `/STB` rising edge. | `10` |
| `10` | Drive `0x01` for the next byte slot. On its rising edge, return to `00`. | `00` |

The one-strobe wait in state `01` means the replacement byte is not necessarily the immediately following byte; preserve this behavior until a bus capture shows whether the real protocol expects a gap. Pattern A and B can match while the FSM is in `00`; after pattern A matches it goes directly to state `10` and drives on the next slot. Both patterns are tried every byte until one matches.

## 6. CD patcher

Kicked by the master in state `0010` when the sampled byte is **not** `0x1E`.

| CD state | Action | Next |
|---|---|---|
| `0000` | Idle; wait for `cd_kick`. | `0001` |
| `0001` | Wait for `41 00` or `61 00` pattern. | `0010` on match |
| `0010`-`1100` | Count one strobe per state (11 states: 0010, 0011, 0100, 0101, 0110, 0111, 1000, 1001, 1010, 1011, 1100). | increment |
| `1101` | Drive `0x91` for the next byte slot. | `1110` on that slot's rising edge |
| `1110` | On the next strobe, sample the bus: if it is `0x21`, acknowledge and return to `0000`; otherwise restart at `0001`. | `0000` + ack, or `0001` |

The acknowledgement tells the master to continue to the `FA FF FF` / auth phase. If the console/DSP does not return `0x21`, the patcher retries its pattern search. The 12-state count after `41/61 00` (states `0010` through `1101` inclusive) is part of the protocol timing; verify on a capture.

## 7. DVD patcher

Kicked by the master in state `0010` when the sampled byte is **`0x1E`**.

| DVD state | Action | Next |
|---|---|---|
| `0000` | Idle; wait for `dvd_kick`. | `0001` |
| `0001` | Wait for `10 F7` or `10 03` pattern. | `0010` on match |
| `0010`-`1000` | Count one strobe per state (7 states: 0010, 0011, 0100, 0101, 0110, 0111, 1000). | increment |
| `1001` | Drive `0xB3` for the next byte slot. | `1010` on that slot's rising edge |
| `1010` | On the next strobe, sample the bus: if it is `0x23`, acknowledge and return to `0000`; otherwise restart at `0001`. | `0000` + ack, or `0001` |

Note: state `1001` is the drive state; there are 8 states from `0010` through `1001` inclusive.

## 8. Authentication patcher

Triggered by the master at state `1000` (after the three `FA FF FF` matches). It stays active while 16 bytes are clocked out, then deactivates.

- On activation: `auth_state=0`, `auth_active=1`.
- While active, on each `/STB` rising edge:
  - Drive the table byte selected by `(round, region, auth_state)` for that byte slot.
  - Increment `auth_state` modulo 16; after state 15's edge, set `auth_active=0` (the master's state `1010` then sees inactive).
- Table address = `{round, region[1:0], auth_state[3:0]}`: 1 + 2 + 4 = 7 bits.
- 3 regions × 2 rounds × 16 states = **96 bytes** total.
- Round 0 is used first; round 1 is used after the master loops with `round=1`.

Reference table location (not reproduced here): `fpga/DMS3.vhd` lines 1240-1379. The values are protocol responses, but they come from an unlicensed archive and should be independently verified or replaced with an independently sourced table before shipping. Keep the table in a separate source file with explicit provenance.

The 16 replacement bytes are driven back-to-back on 16 successive byte slots. The CPU should preload them into a FIFO/DMA before auth starts (the three `FA FF FF` matches plus master pipeline states give a predictable lead time).

## 9. Output priority

DMS3 drives `CDVD_D` whenever any patcher's output-enable is active. If multiple are active, the later assignments in the RTL win: `book type` > `auth` > `DVD` > `CD`. In normal operation the phases are sequential, so this only matters for fault handling. Safer clean-room behavior: enforce mutual exclusion by state machine design and assert only one driver at a time.

## 10. SCEX generator

SCEX is a slow, modulated serial line used for PS1 disc authentication. The DMS3 RTL generates it from the IOP clock; exact mapping to an RP2040/RP2350 clock requires a fractional divider or a counter at a convenient clock.

### 10.1 Waveform

- `scex_out = carrier AND bit_value` while running; output is high-Z when stopped.
- `carrier` toggles every `carrier_max + 1` IOP clocks (the RTL uses `>= carrier_max`, with a 0-based counter):
  - `0x9A4` = 2468 clocks ≈ 66.95 µs half-period at 36.864 MHz (comment says "70 usec at 37 MHz").
  - `0x900` = 2304 clocks ≈ 62.5 µs at 36.864 MHz (comment says "70 usec at 32 MHz").
- One output bit = **29 carrier half-periods**: `sub_bit_count` counts 0..28 (0x1c), and when it reaches 0x1c on a carrier falling edge, the bit index advances.
- One string = **62 bits** (indices 0..61). At index 61 on a carrier falling edge, the string ends and the index resets to 0.
- Each string is repeated `scex_strings_left` times.

This gives a bit rate of roughly 515 bits/s at the 0x9A4 half-period (1 / (29 × 66.95 µs)), and a 62-bit string duration of about 120 ms. 32 strings ≈ 3.85 s; 255 strings ≈ 30.7 s. These approximate durations are useful for logic-analyzer capture settings.

### 10.2 62-bit pattern

Bits 0..17 are 0. Bits 18..53 and 56..61 are fixed. Only bits 54 and 55 depend on region. The full pattern (bit index -> value) is in `fpga/DMS3.vhd` lines 1797-1885; verify it in the capture before shipping.

Region-dependent bits:

| Region | bit 54 | bit 55 |
|---|---:|---:|
| JAP (`00`) | 1 | 0 |
| USA (`01`) | 1 | 1 |
| EUR (`10`/`11`) | 0 | 1 |

Index 61 is `0`; the FSM treats index `0x3d` as the last bit and resets to 0 on that carrier edge.

### 10.3 Trigger and repeat behavior

| Event | Action |
|---|---|
| Mode set to `01` or `11` (and CDVD sm start) | Set `carrier_max=0x9A4`, `gen_count=0xFF`, start emitting 255 strings. |
| PSX BIOS signature `38 00 90 AC 1C 00 88 8C` seen on the BIOS data bus (rising `/OE`/`/CE` reads) | Set `carrier_max=0x900`, restart string output (count remains 0xFF / 255 strings). |
| Tray cycle: `EJECT` low then low->high (after at least one low) | Set `gen_count=0x20` (32 strings) and restart output. Crystal Chip explicitly cycles the tray after enabling SCEX for PS1 to force regeneration. |
| Reset (`reset_n=0`) | Stop output; state returns to init. |

In DMS3 after `psxboot_trip`, state moves to `idle` and starts another 255-string burst with the `0x900` half-period. The `idle` state observes `eject` transitions (pa2/pa3/pa4) to emit 32 strings after a tray close. The `PSX BIOS signature` detector runs continuously on the BIOS bus; it is independent of the CDVD patcher.

SCEX output must be Hi-Z whenever `scex_running=0` and when CDVD patching is not enabled. On Open-DMS, store `region` and `scex` enable in MCU flash so cold boots that never reach OSDSYS can still emit SCEX for a PS1 disc.

## 11. Hardware capture checklist

Before writing PIO programs, capture these with a logic analyzer on a V7/V8:

1. `/STB` idle level, falling/rising edges, byte period, and data setup/hold relative to the edge used by the DSP.
2. Whether `CDVD_D` is driven by the DSP for the whole low pulse and when it releases (so the MCU knows the safe drive window).
3. Byte sequences at power-on with an original PS2 DVD, PS2 CD, PS1 CD, and audio CD. Confirm the patterns in section 3 (especially `03 44 01`, `00 C2`, `1E`, `FA FF FF`, `41/61 00`, `10 F7/03`, book-type patterns).
4. Behaviour on tray open/close and reset, and whether `/STB` pulses while the tray is open.
5. SCEX waveform while booting a PS1 disc with a known-good DMS3/Crystal Chip/Modbo chip installed: measure carrier half-period, bit period, string length, repeat count, idle level, and verify the 62-bit pattern and region bits.

Do not connect an RP2040/RP2350 to a console's CDVD bus and drive it until the drive windows are confirmed and protected with series resistors. Capture first, drive later.
