# Open-DMS: DMS3 feature parity on the fruitchip platform

**Status:** design RFC, no hardware validation yet.  
**Fork:** `Gadorach/fruitchip`, branch `open-dms`.  
**Upstream base:** `awaken1ng/fruitchip` master `762e7b0` (2026-01-03, GPL-3.0).

This document proposes how to grow the RP2040 fruitchip into a single-chip, open-source replacement for a DMS3-class PS2 modchip, starting with the fat **V7/V8 (GH-019/GH-022, ROM 1.60)**. It is a compatibility and bring-up plan, not a claim that full DMS3 parity already works.

## 1. Short version

- **Use fruitchip as the base.** It already has the hard software part: a reliable boot-ROM-bus hook into OSDSYS, a loader, a menu, app launching, settings, and an update path. PR #2 tested it on an **SCPH-39000** and an SCPH-77000, so the V7/V8 ROM 1.60 hook is not theoretical. The upstream README ("Only 77k and 2.20 90k were tested") is stale.
- **Do not reimplement DMS3's boot-stream/kernel-patch mechanism.** Fruitchip hooks OSDSYS directly. That is enough for fast boot, memory-card/HDD app boot, video options, and a menu. There is no need for a 64 KiB encrypted flash image, a kernel patch, a custom EELOAD, or a BIOS-bus boot handshake.
- **The genuinely missing DMS3 features are two timing-critical hardware blocks plus software boot UX:**
  1. **CDVD DSP bus patcher** (PS2 disc authentication, book type, CD/DVD ID responses);
  2. **SCEX generator** (PS1 disc authentication);
  3. software parity: DMS3 button/default boot modes, PS1 boot path, video fixes and ATAD patching.
- **Baseline fruitchip firmware works on a 3.3 V RP2040 with 22 signal wires** (11 existing boot-ROM wires, 8 CDVD data, CDVD strobe, SCEX, eject). A Pico/Pico 2 exposes 26 GPIO, so the core fits on an off-the-shelf module.
- **For the full hardware engine, prefer RP2350B for the production board.** It has 48 GPIO, 12 PIO state machines across 3 PIO blocks, 16 DMA channels and 520 KiB SRAM. RP2040/Pico 2 remain useful for Phase 1 software bring-up and may be enough with a tightly packed PIO design, but RP2350B removes the resource risk. PIO code is intended to be portable between both families.

## 2. What fruitchip already does

### 2.1 Hook mechanism

Fruitchip wires to the PS2 boot ROM: data `Q0..Q7`, `/CE`, `/OE`, and `RESET`. Three PIO state machines watch the bus, inject bytes by overriding the data bus while `/OE` is active, and receive bytes when the EE writes to a boot-ROM address. The EE side talks to the chip through a tiny mailbox at `BOOT_ROM_ADDR` (`0x1FC000C0` on EE, `0xBFC000C0` on IOP); writes are command bytes, reads return status and data.

Relevant upstream files:

| File | Role |
|---|---|
| `fruitchip-fw/include/boot_rom/boot_rom.pio` | read sniffer, write sniffer, data-out SM |
| `fruitchip-fw/src/boot_rom/data_out.c` | DMA control blocks, status/CRC/busy protocol, byte-out IRQ |
| `fruitchip-fw/src/boot_rom/read/idle.c` | dispatch on bytes `0x7F` (ELF) and `0x07` (IOPBOOT) |
| `fruitchip-fw/src/boot_rom/read/osdsys.c` | match OSDSYS ELF header, then syscall table; inject stage 1 at syscall 7 (`ExecPS2`) |
| `fruitchip-fw/src/boot_rom/write/idle.c` | command parser |
| `fruitchip-fw/src/boot_rom/write/flash.c` | flash erase/write/reboot commands |
| `fruitchip-fw/src/boot_rom/write/kv.c` | settings key/value store |
| `fruitchip-include/modchip/cmd.h` | command numbers, settings keys, pin IDs |
| `fruitchip-loader/ee/stage1` | injected into OSDSYS; downloads stage 2 and checks CRCs |
| `fruitchip-loader/ee/stage2` | clears user RAM, runs the embedded menu ELF |
| `fruitchip-menu` | boot list, OSDSYS options, autoboot, update UI |
| `fruitchip-fw-apps` | builds the app partition: PS2BBL (MX4SIO/MMCE), OSDMenu, PS2Link |

The OSD hook matches the OSDSYS ELF header (magic `7F 45 4C 46`, entry `0x100008`, 8 sections, `.shstrndx = 7`) and then the `ExecPS2` syscall table entry (`06 00 03 24 ... 00` followed by `07 00 03 24 ...`). PR #2 added 25 ns read-sniffer delays and special handling for ROM 1.60, and reported it working on 39000 and 77000. SCPH-39001 should use the same ROM 1.60 path, but that exact model still needs a confirmation test.

### 2.2 Current features

- OSDSYS hook, boot menu, bundled apps (`OSDMenu`, `PS2BBL MX4SIO`, `PS2BBL MMCE`, `PS2Link`), `mass:/RESCUE.ELF` USB rescue.
- Autoboot: selected item, delay, persisted in RP2040 flash.
- OSDSYS options: skip opening, boot into browser, skip memory-card update, skip HDD update.
- OSD update UI: scans for update files on USB, writes the inactive firmware partition, bootloader CRC-checks and swaps.
- Status LED (RGB or single LED); pin-report command for diagnostics.
- `fruitchip-fw-apps` already bundles OSDMenu, which adds menu-driven booting from HDD/MMCE/MX4SIO/UDPBD/iLink, Neutrino GSM video modes, PS1 DKWDRV launching, and OSD config. Those are useful building blocks, but they are *opt-in apps*, not automatic DMS3 button/default boot behavior.

### 2.3 What is missing relative to DMS3

DMS3 (2.4b7, FPGA rev 0x39 reference) provides:

1. **PS2 disc authentication bypass** via CDVD DSP response patching, and book-type spoofing.
2. **PS1 SCEX generation** for PS1 backups/imports.
3. **Button/default boot selection before OSDSYS behavior takes over:** Cross = PS2, Circle = PS1, Square = DVD, Triangle = memory-card ELF, Start = HDD, Select = fast boot, L1 = settings; default Normal/Fast/Card/HDD.
4. **Software fixes:** PS2 video fix (colour carrier/force PAL/force NTSC/PAL60), PSX video fix, ATAD auto-patch.
5. **Settings in a memory-card file** (`mc0:/DMS3/dms3.conf`) and a PS2-side settings UI/updater. Fruitchip's RP2040 flash settings are better for reliability; a memory-card-compatible import/export is optional.

Fruitchip can do (3), (4), and a better version of (5) entirely in PS2-side software once it is booted, with the caveat that its hook runs when OSDSYS starts rather than at reset. (1) and (2) require new MCU hardware logic.

## 3. Fork survey

Reviewed 2026-12; GitHub reported three forks of `awaken1ng/fruitchip`.

| Repository | Head at review | Delta from upstream | Useful? |
|---|---|---|---|
| `awaken1ng/fruitchip` | `762e7b0` | baseline | Yes, fork base |
| `minecraftGman/fruitchip` | `f8f2935` | +18 commits: SSD1306 I2C OLED driver, OLED status screen, boot splash, multi-line centred font, About/Credits changes, board config OLED pins | Optional UX harvest. Adds `fruitchip-fw/src/oled.c`, `fruitchip-fw/lib/ssd1306/`, menu splash. No DMS3 features. Needs pin/board review; core1 registers as a multicore-lockout victim because OLED work can overlap flash writes. |
| `Tna9rish/fruitchip` | `20d6ec1` | +2 CI-only commits; drops the upstream multi-job workflow to a single build | No code to harvest beyond CI experiments |
| `pcm720/fruitchip` | `762e7b0` | none | No |

Related but not a fork:

- **`saildot4k/Crystal-Chip-R34-v6`** / **`-v5`** (GPL-2.0) are maintained 2007 Crystal Chip firmware/script trees. `SRC/CCHW.S` defines the PS2-side hardware interface (`CC_CDVD_SetPatchCtrl`, bits `CDVD_MECHA_EN`, `CDVD_SCEX_EN`, `CDVD_BT_EN`, region fields `CDVD_SCEI/A/E`). `SRC/OSDPAY.S` shows how it toggles disc auth around the PS2LOGO and PS1 boot hooks, derives SCEX region from ROMVER (`I`/`A`/`E`), and cycles the tray to regenerate SCEX. This is excellent **behavioral reference** for the software flow in Phase 2. It has no FPGA/CPLD RTL. Its GPL-2.0-only license is not compatible with copying code into this GPL-3.0 fork, so use it as a reference and write independent code.
- **MMCE boot is already in upstream fruitchip** via the `PS2BBL (MMCE)` app (`make packed MMCE=1`) and `OSDMenu`, both built into the app partition. Crystal Chip v5's `BOOT_DEV=4/5` path is an *automatic* `moduleload ... mmce0:/BM/...` variant using `MMCEMAN.IRX` from `mc0:/BM/SHARED`. See [matrix-modbo-notes.md](matrix-modbo-notes.md).
- **Matrix Infinity / Modbo 5.0D flash dumps** are obfuscated/encrypted. The official 1.93 updater is unpacked and its flash-programming protocol recovered; the main encrypted core still needs the chip's decryption logic or a physical-chip oracle. Details, image layout and dump hashes are in [matrix-modbo-notes.md](matrix-modbo-notes.md); the proposed reuse/oracle experiment plan is in [matrix-key-strategy.md](matrix-key-strategy.md).

## 4. Target architecture

```text
                    PS2 V7/V8 console
   BIOS bus: Q0..Q7, /CE, /OE, RESET          CDVD bus: D0..D7, /STB
   SCEX, EJECT, 3V3, GND                     (CDVD DSP side)
        |                                           |
        |  11 wires                                 |  10 wires + SCEX
        v                                           v
  +---------------------- RP2040 / RP2350 -----------------------+
  | PIO0: read sniffer, write sniffer, data-out (existing)        |
  | PIO1/2: CDVD patchers (book type, CD/DVD ID, auth)            |
  | PIO / PWM: SCEX emitter                                       |
  | core0: existing mailbox + boot-ROM handlers                    |
  | core1: DMS3 engine control, settings, status LED/OLED          |
  | USB / QSPI flash: firmware, apps, settings, updates            |
  +-------------------------------+--------------------------------+
                                  |
                     fruitchip loader + menu + bundled apps
                     (OSDSYS hook, boot selection, OSDMenu, ...)
```

The PS2-side and MCU-side protocols are independent:

- **Boot path:** fruitchip's existing boot-ROM hook injects stage 1 when OSDSYS starts. Stage 1 downloads stage 2 and the menu. No change to the injection mechanism is needed for Phase 1.
- **Disc path:** the MCU snoops/drives the CDVD bus and SCEX line directly. It does not need to be synchronized with the OSDSYS hook, except that the PS2-side loader tells it which mode/region to use and when to enable/disable auth.
- **Mailbox:** reuse the existing `BOOT_ROM_ADDR` byte protocol. Add a group-0 command, e.g. `MODCHIP_CMD_DMS3_MODE`, with XOR-complemented arguments, plus a readback/status command and persistent settings keys.

### 4.1 Mode and region handshake

DMS3's FPGA has a 2-bit mode set by EELOAD before boot:

| Mode bits | CDVD patcher | SCEX | DMS3 use |
|---|---|---|---|
| `00` | off | off | DVD mode (chip effectively passive until next reset) |
| `01` | off | on | PS1 boot |
| `10` | on | off | normal PS2 boot (DMS3 writes byte `6`) |
| `11` | on | on | not used by 2.4b7, but supported by the RTL |

For Open-DMS, expose explicit flags rather than a raw 2-bit value:

```text
region     : JAP (00) / USA (01) / EUR (10)
cdvd_auth  : enable CDVD authentication replacement table
cdvd_book  : enable book-type spoof
scex       : enable PS1 SCEX generator
```

- The loader reads the console region on the PS2 side. `rom0:ROMVER` is the clean public source (`I` = Japan, `A` = USA, `E` = Europe; Crystal Chip reads the same byte at `0x1FC8FF52`). The MCU stores region in its flash settings so SCEX works on a cold boot before the loader has run.
- On a normal PS2 boot, the menu/loader sets `cdvd_auth|cdvd_book`, `scex=off` before launching OSDSYS or a disc.
- For a PS1 boot, set `scex=on`, `cdvd_auth=off`, `cdvd_book=off`, optionally pulse tray open/close to make the drive re-run SCEX, then load the PS1 boot path (Phase 2).
- At cold power-on, the MCU loads stored DMS3 settings. If SCEX is configured for auto PS1 discs, it can start the SCEX emitter immediately, without waiting for the OSDSYS hook. This matters because a PS1 disc inserted at power-on may never reach OSDSYS.
- Default all DMS3 hardware patches to **off** until explicitly enabled by the user, so an installed chip cannot break boot on a console whose CDVD wiring differs.

### 4.2 Why not port DMS3's boot hook?

DMS3's FPGA takes over the BIOS bus from reset/sync onward, streams a kernel patch and LZO EELOAD into the PS2, and sets its mode register from that EELOAD. It is elegant for an FPGA but has no advantage here:

- It requires real-time bus response from the first BIOS accesses after reset and a custom kernel patch/EELOAD, which is exactly the proprietary part we want to avoid.
- Fruitchip's OSDSYS hook already gets code execution early enough to offer a menu, load any ELF, and configure the disc engine before OSDSYS or a disc starts.
- Keeping the hook and the disc engine independent means failures can be isolated: if the CDVD engine is disabled, the existing RP2040 fruitchip still works as a homebrew modchip.

## 5. Hardware pin plan

Assumes RP2040/RP2350 GPIO numbering. On Pico / Pico 2, GP0-GP22 and GP26-GP28 are exposed (26 GPIO); GP23-GP25 are not all available on the header. On a custom RP2040/RP2350B board, all 30/48 GPIO are available.

| Signal | Pico / Pico 2 GPIO | Direction | Notes |
|---|---:|---|---|
| Boot ROM `Q0..Q7` | GP0..GP7 | bidirectional | Must be consecutive for PIO `in/out pins, 8`; upstream default uses GP0..GP7 on Pico |
| Boot ROM `/CE` | GP8 | input | read/write sniffer |
| Boot ROM `/OE` | GP9 | input | read sniffer, data-out timing |
| `RESET` | GP10 | input | reset IRQ and state reset |
| CDVD `D0..D7` | GP11..GP18 | bidirectional | Consecutive; drive only during patched byte windows |
| CDVD `/STB` | GP19 | input | byte strobe; data sampled on rising edge in DMS3 reference |
| `SCEX` | GP20 | output / Hi-Z | Push-pull while active, Hi-Z otherwise, as in DMS3 RTL |
| `EJECT` | GP21 | input | tray state / SCEX regeneration trigger |
| Spare | GP22, GP26..GP28 | — | UART, OLED, or debug; RGB LED on GP25 (Pico) |
| 3V3, GND | power | — | 3.3 V logic design. RP2040 GPIO is not 5 V tolerant; RP2350 A4 and later add 5 V-tolerant digital inputs (ADC-capable pins excluded), but outputs are still 3.3 V. Verify voltage levels on the console. |

Notes:

- `fruitchip-fw-board/*.cmake` currently defines only `BOOT_ROM_Q0_PIN`, `BOOT_ROM_CE_PIN`, `BOOT_ROM_OE_PIN`, `RST_PIN`, optional LED/UART and flash size. A DMS3 board file must add the CDVD/SCEX/eject pins and compile definitions once the firmware consumes them.
- The Pico form factor is for bench bring-up. It exposes enough GPIO for the 22 signal lines, but uses a USB connector and a relatively large PCB. The production target should be a small custom board (RP2350B, USB-C or pogo pads, external QSPI flash, series/ESD/pull-up passives, test points).
- The 77k/90k fruitchip wiring uses series resistors on `/CE`, `/OE` and `RESET` and direct data-bus connections. For V7/V8, follow a proven DMS3/Modbo V7/V8 installation diagram for the exact points and passives. In particular, the CDVD data-bus override network and SCEX drive strength have not been validated by this fork yet; start with a current-limited bench setup and a logic analyzer.
- The PS2 boot ROM bus and CDVD bus are separate; there is no shared GPIO or tri-state conflict between them. SCEX must remain Hi-Z until the engine is enabled.

### 5.1 MCU choice

| Device | GPIO | PIO blocks / SMs | DMA | RAM | Flash | Fit |
|---|---:|---:|---:|---:|---:|---|
| RP2040 | 30 (26 on Pico) | 2 / 8 | 12 | 264 KiB | external QSPI (2/4/8/16 MiB) | Phase 1 proven; full 4-patcher PIO engine tight |
| RP2350A | 30 (26 on Pico 2) | 3 / 12 | 16 | 520 KiB | external QSPI | Good bring-up / compact option; same PIO budget as B |
| RP2350B | 48 | 3 / 12 | 16 | 520 KiB | external QSPI | **Recommended for the full production board** |

PIO program memory is 32 instructions per PIO block, shared by all four SMs in that block. The existing boot-ROM programs use about 23 instruction slots in PIO0, leaving 9. The CDVD engine needs several independent state machines (book-type watcher, CD/DVD patcher, auth table driver, master sequencer). RP2350B's third PIO block is the main reason it is the safer production choice. The exact PIO allocation belongs in the Phase 3 implementation; see [cdvd-protocol.md](cdvd-protocol.md).

## 6. Software parity plan

All of this is PS2-side code in `fruitchip-loader` / `fruitchip-menu`, not MCU timing logic.

| DMS3 feature | Open-DMS implementation | Notes |
|---|---|---|
| Normal PS2 boot | existing boot list -> `LoadELFFromFile("rom0:OSDSYS", ...)` | keep `DISABLE_NEXT_OSDSYS_HOOK` before loading OSDSYS |
| Fast boot | parse `SYSTEM.CNF` `BOOT2=` from the disc and `LoadExecPS2`, or delegate to OSDMenu/PS2BBL | DMS3 does this inside EELOAD; clean-room code can follow public PS2SDK patterns |
| Memory-card ELF boot | launch `mc0:/BOOT/BOOT.ELF` (and `mc1:`) | configurable path; same as DMS3 Dev.olution 1/OSDMenu |
| HDD boot | use PS2SDK `ATAD`/PFS or launch OSDMenu/PS2BBL HDD paths | DMS3 uses an embedded IOP helper + Dev.olution 2; no need to copy its binary |
| MMCE boot | already upstream: `PS2BBL (MMCE)` app and `OSDMenu`; optional native autoboot entry | Crystal Chip v5 `BOOT_DEV=4/5` is behavioral reference only |
| PS1 mode | menu item / Circle shortcut sets `scex=on`, CDVD auth off, pulses tray, then enters PS1 boot | Crystal Chip OSDPAY provides behavioral reference; exact PS1 launch API needs console testing |
| DVD mode | mode `00` (no hardware patch) and launch OSD/browser or DVD player | matches DMS3's Square/DVD mode writing mode byte 0 |
| PS2 video fix | use OSDMenu/Neutrino GSM or clean-room kernel video hook | DMS3 values: None / Colour carrier / Force PAL / Force NTSC / PAL60 |
| PSX video fix | OSDMenu/OSDMenu's PS1 options or clean-room hook | DMS3 bool option |
| ATAD auto-patch | PS2SDK HDD path or OSDMenu/BBL drivers | DMS3 bool option |
| Button shortcuts | early menu input handling before autoboot | DMS3 order: Cross, Circle, Square, Triangle, Start, Select, L1 overrides saved default |
| Autoboot/default mode | existing `autoboot_item_idx` + delay; map Normal/Fast/MC/HDD | already partially present |
| Settings | extend RP2040 KV keys (`MODCHIP_SETTINGS_*`) | no need for `mc0:/DMS3/dms3.conf`; optional import/export if desired |
| Updater | existing OSD update flow | do not copy DMS3's updater |

Key difference from DMS3: the fruitchip hook runs when OSDSYS begins, not at reset. That is early enough for a menu, but "boot the inserted disc directly without any menu" becomes "loader configures the chip and launches OSDSYS/disc automatically." If the boot timeout should be zero for a disc, the loader can auto-select OSDSYS when a disc is detected.

## 7. Phased implementation

### Phase 0 - fork and baseline (done)

- Fork to `Gadorach/fruitchip` (GPL-3.0 preserved).
- Add this design note and the CDVD protocol note.
- Next: confirm upstream builds from the fork and run upstream's OSD hook on a ROM 1.60 console with only the 11 boot-ROM wires. Use the existing `waveshare-rp2040-tiny` or `yd-rp2040` board config for this baseline; do not add CDVD wiring until the hook and menu are confirmed.

### Phase 1 - software-first DMS3 UX

- Add a `dms3-v7v8` board file (boot-ROM pins + reserved CDVD/SCEX/eject pin definitions) and a CMake option so upstream boards are unaffected.
- Add DMS3 settings keys and menu page: disc auth on/off, SCEX on/off, book type on/off, region auto/override, video options, default boot mode.
- Add DMS3-style button shortcuts in the loader/menu once PADMAN is loaded. Preserve fruitchip's existing boot list and autoboot.
- Read `rom0:ROMVER` and store region + mode through a new mailbox command (MCU can accept the command before the disc engine exists; store it and return OK/unsupported).
- Reuse OSDMenu/PS2BBL for fast boot, HDD, and video experiments before writing new hooks.

### Phase 2 - CDVD and SCEX engine on the MCU

- Capture real CDVD bus traffic on a V7/V8 with a logic analyzer (stock console + original PS2 CD/DVD and PS1 discs) and compare against [cdvd-protocol.md](cdvd-protocol.md). Record `/STB` idle level, edge used for sampling, byte period, setup/hold, and which byte slots are patched.
- Implement the PIO capture front end first, without driving any bus. Decode bytes in firmware/DMA and log them over USB/UART/RTT. Confirm the pattern triggers (`03 44 01`, `00 C2`, `1E`, `FA FF FF`, `41/61 00`, `10 F7/03`, book-type patterns) appear where the DMS3 RTL says they should.
- Add boot-type and CD/DVD ID patchers, then enable one at a time with a series-resistor protection network. Verify the replacement bytes with a logic analyzer before connecting a console's CDVD DSP.
- Add the 16-byte auth table driver. Start with a user-supplied or verified table; confirm the provenance of the 96 table bytes before shipping.
- Add SCEX output using PIO/PWM at IOP-clock-derived timing: carrier half-period 0x9A4 (and 0x900 after the PSX BIOS signature), 29 half-periods per bit, 62-bit string, region bits at positions 54/55, repeat counts 255 / 255 / 32. Validate with an oscilloscope/logic analyzer against a known-good PS1 boot.
- Test PS2 backups/imports and original discs, then PS1 backups/imports and original discs. Keep a "DMS3 hardware patches off" fallback in settings.

### Phase 3 - compact single-chip board and release

- RP2350B board: 48 GPIO, 3 PIO blocks, USB-C, 8 MiB QSPI flash, 3.3 V regulator (or 5 V->3.3 V), ESD and series resistors, test points, status LED, optional I2C OLED header.
- Harvest `minecraftGman`'s SSD1306/splash code only as an optional board feature, with attribution and a pin-conflict check.
- CI: build `dms3-v7v8` firmware, bootloader, menu, and apps; add a host-side parser/unit test for the CDVD PIO trace decoder and SCEX pattern generator; keep upstream board builds passing.
- Document installation points per motherboard revision, power isolation for USB flashing, and recovery via USB rescue/BOOTROM.

## 8. Open risks and questions

1. **CDVD timing is the main unknown.** DMS3 used a 36.864 MHz FPGA with a four-stage strobe synchronizer. RP2040/RP2350 PIO can sample at 150-240 MHz, but the byte period, bus turnaround and drive windows must be captured before choosing PIO vs CPU-assisted injection. If the bus is too fast for two PIO blocks, RP2350B is required.
2. **PS1 boot entry.** The cleanest path on a hooked console is to enable SCEX, cycle the tray, then enter PS1 mode via the same mechanism as Crystal Chip's OSD patch or via OSDMenu/PS1DRV. This needs testing on hardware; do not claim Circle-to-PS1 works until it is observed.
3. **Cold-boot region/mode.** If a PS1 disc is inserted at power-on and never reaches OSDSYS, SCEX settings must already be stored in MCU flash. The region must be learned on a prior normal boot (or decoded from the BIOS bus). This is a difference from DMS3, which latches region from the early BIOS stream on every boot.
4. **Legal/provenance.** The fork is GPL-3.0. Do not copy `DMS3.vhd` RTL into it; the archived RTL has no explicit license. Use the annotated protocol notes and independent logic-analyzer captures. The 96-byte CDVD auth table and SCEX pattern are protocol data but should be verified and documented separately. Crystal Chip R34 is GPL-2.0-only and cannot be copy-pasted into GPL-3.0 code; use it as a reference only.
5. **Electrical integration on V7/V8.** Fruitchip's existing install guide is for 77k/90k boot-ROM-style wiring. The CDVD/SCEX/eject points and series resistors must come from a DMS3/Modbo V7/V8 diagram and be verified with an oscilloscope. RP2040 I/O is 3.3 V and not 5 V tolerant (RP2350 A4+ adds 5 V-tolerant digital inputs, not 5 V outputs); verify logic levels and never drive a bus outside its valid windows.
6. **No hardware has been tested in this fork yet.** Phase 0 baseline confirmation should happen before CDVD wiring. Any claim of "DMS3 parity" is premature until PS2 backups, PS1 backups, and original discs all pass on a V7/V8 test console.

## 9. References

- Upstream fruitchip: <https://github.com/awaken1ng/fruitchip>
- Upstream PR #2 ("OSD Hook fixes for PGIF consoles", tested 39000 and 77000): <https://github.com/awaken1ng/fruitchip/pull/2>
- Fork PR/issue references: upstream README supported models and issue #3 (2.30 black screen), issue #4 (standard Pico board).
- Crystal Chip R34 v6: <https://github.com/saildot4k/Crystal-Chip-R34-v6> (`SRC/CCHW.S`, `SRC/OSDPAY.S`).
- DMS3 FPGA behaviour summary: `Gadorach/dms3-firmware-analysis` `fpga/README.md`, `fpga/DMS3.vhd` (rev 0x39, unlicensed archive).
- OSDMenu: <https://github.com/pcm720/OSDMenu>; PS2BBL: <https://github.com/israpps/PlayStation2-Basic-BootLoader>.
