# Matrix Infinity / Modbo 5.0D firmware and MMCE notes

**Status:** static analysis only, no chip or console tests. This note records what is (and is not) recoverable from the public Matrix/Modbo dumps and the official 1.93 updater disc, and how MMCE boot relates to the fruitchip/Open-DMS work.

## 1. Short answer

- The public **Modbo 5.0D / Matrix Infinity flash images are obfuscated/encrypted**. No public key, keystream or decryption utility was found in the archive, the 78edu dump repository, or web/code searches.
- The **official updater is not encrypted in the same way**: its outer `I.ELF` is an LZO/LZSS-style packed PS2 ELF, and after decompression it is a normal plaintext EE program. It contains the complete flash-programming protocol and an embedded 64 KiB flash image. It **does not decrypt** the flash image; it writes the bytes as-is through the modchip's BIOS-bus mailbox.
- We can decompile the **updater** and the **plaintext boot stubs** today. Decompiling the main firmware that runs from the encrypted flash region needs the chip's decryption/obfuscation logic. The best route with physical Modbo chips is to use a chip as a decryption oracle (the plaintext stage-1 stub tells us how to ask it for decrypted bytes), or to dump and reverse the FPGA/CPLD configuration.
- **Fruitchip already bundles MMCE boot support upstream** in two forms: the `PS2BBL (MMCE)` app and `OSDMenu`, which can launch software from MMCE/BDM devices. Crystal Chip v5's MMCE support is a useful reference for an *automatic* MMCE boot path (`moduleload ... mmce0:/...`), but it is not necessary to port its code.

## 2. Dump identification

The archive has no file named for `P25D40H`, but several 512 KiB dumps match the expected Modbo 5.0D capacity and layout:

| File in `ps2-modchip-files` | Size | MD5 | Notes |
|---|---:|---|---|
| `MODBO50.BIN` | 512 KiB | `6f555fa7545cd14b1d7f9eb4e4451655` | Primary Modbo 5.0D image; identical to the trimmed P25Q80H dump |
| `Modbo 50D P25Q80H (trimmed).bin` | 512 KiB | `6f555fa7545cd14b1d7f9eb4e4451655` | Same image as `MODBO50.BIN` |
| `Modbo 50D P25Q80H.bin` | 1 MiB | `5ba7f5164f704ae6631d8fb9b5f57bb8` | Two identical 512 KiB copies; an addressing artifact of dumping a 1 MiB part, not a different image |
| `Modbo 50D SY25Q40Z-25Q40.bin` | 512 KiB | `921a165c1804e5268285fb2b362bf671` | Differs from `MODBO50.BIN` only in the second 64 KiB bank at `0x10000`, `0x17000` and `0x1F000` |
| `Matrix Infinity 1.93 SA25F005.bin` | 64 KiB | `5ee97355b563b11c8b52c54129501570` | Matches the 64 KiB image embedded in the official 1.93 update disc (except the `0xE000` logo area) |
| `Modbo_4.0_1.93.bin` | 128 KiB | `3b3be5d39c194250df61aa099fd0e427` | Two 64 KiB banks: first populated, second blank except for a plaintext stub |
| `Modbo_750_1.99.bin` | 128 KiB | `ad959b145f39203f03b0dd67766d82fa` | Same two-bank structure; first bank differs in the version/table area |

To identify a physical P25D40H, read it as a 512 KiB SPI flash with a programmer and compare SHA-256 with `MODBO50.BIN` (`b5a7616101d3d32bc24697ef948c93b8134a393310feb41e9c7c2eb5d82c659f`). A different hash is still useful as another sample, especially if it is a new Modbo 5.0D variant.

## 3. Flash encryption/obfuscation findings

There is no public evidence that Matrix's flash key was ever released. What the dumps show:

- The 64 KiB primary image starts with plaintext `FF FF "Infinity v1.93"` and then high-entropy data. Most of the image is not directly recognizable as PS2 code.
- The main high-entropy core (`0x1000..0x9FFF`) is **byte-identical** across Matrix Infinity 1.93, Modbo 4.0 1.93 and Modbo 5.0. Version differences are concentrated in the header (`0x0000`), a ~1 KiB block at `0x0A000`, the boot-logo area at `0x0E000`, and the plaintext stub at `0x0F500`.
- That consistency is useful: it means the cipher/obfuscation is deterministic, and the unchanged core is a fixed build artifact. It does **not** give us the plaintext. The image is probably decrypted by the chip (Actel APA075 on original Matrix boards, clone FPGA/CPLD on Modbo) while serving it to the PS2.
- The 78edu repository README explicitly calls its dumps "obfuscated/encrypted" and says the SPI address access timeline is still needed to understand the encryption. No later decryption work was found.
- No key material was found in the official updater disc: the updater writes the embedded 64 KiB image byte-for-byte and only adds its own simple rolling XOR (`0x2D`, then XOR `0xA7` and address mixing) to bytes received from the chip's mailbox.

### 3.1 Official updater disc

Source: `Firmware Updates/Matrix Infinity/InfinityFW193.zip` in `ps2-modchip-files`.

- `infv193.bin` is a Mode 2/2352 CD image. Stripping sector headers gives an ISO containing:
  - `SYSTEM.CNF`, `PSX.EXE`, `I.ELF`, `DATA.BIN`, `DUMMY.BIN`, `DUMMY2.BIN`, `ILOGO.BMP`, `READMEV193.TXT`.
- `I.ELF` (108,916 bytes) has a plaintext ELF `.text` but its `.rodata` is packed. The outer stub calls a decompressor at `0x7001F8` with source `0x702540` and destination `0x800000`.
- `.rodata` begins with an 8-byte header: decompressed size `0x322A8` (205,480) and compressed size `0x16B3C` (92,988). The packer is the same LZO/LZSS-style format used by PS2 update utilities (our emulation of `0x7001F8` under Unicorn recovered the 205,480-byte payload at `0x800000`, MD5 `ef4cc2dbcaba8b86bcfacd2b618b937a`).
- The unpacked payload has readable strings such as `Infinity v1.93`, `PROGRAMMING :  0%`, `PRESS START TO UPDATE`, `PROGRAMMING OK`, `PROGRAMMING FAILED`, and a 64 KiB copy of the flash image starting at payload offset `0xCFB0` (`0x80CFB0` virtual).
- That embedded 64 KiB image is identical to `Matrix Infinity 1.93 SA25F005.bin` up to offset `0xE000`, and has `0xFF` throughout the `0xE000..0xFFFF` logo area where the dump contains logo data. This confirms the updater ships the flash image as-is (the `0xE000` area is a user-customizable logo partition).
- `DATA.BIN` (32,768 bytes) is plaintext MIPS code, not another encrypted copy. It is not needed to understand the updater's flash path, but it is available for follow-up analysis.

### 3.2 Flash programming protocol recovered from the updater

The unpacked payload contains two implementations of the chip mailbox, selected by the console ROM version:

- **Older path (`0x800FB0`)**: builds a 128-bit command block at EE `0x801010`, writes it to `0x1FC00000` with `sq`, reads responses from `0x1FC006F8..0x1FC006FB`, and retries if needed.
- **Newer path (`0x801020`)**: writes the command bytes to `0x1FC00000` one byte at a time (with a read from `0x1F40200F` between bytes), then reads the 64-bit/16-bit response at `0x1FC006F8/0x1FC006FA`. This is the same mailbox code that the plaintext boot stub contains at `0xF500`, `0x1FF00`, and `0x7FF00`.

The key payload functions are:

| Address | Role |
|---|---|
| `0x8014A0` | busy-wait delay |
| `0x8014F0` | framed mailbox transfer: sends a write command byte (`0xA200 | byte`) for each header byte, then reads (`0x1A100 | byte`) for each data byte; bracketed by `0xA000` and `0xA001` commands |
| `0x8015D0` | reads one status byte via command `0x05` |
| `0x801600` | polls status bit 0 |
| `0x801638` | sends command `0x06`, then `[0x01, mode]` (enter programming mode) |
| `0x8016A0` | waits for ready, sets the low two mode bits |
| `0x8016F0` | sends `0xAB` and reads a 32-bit chip/version word; expects `0x007F7C9D` or `0x007F7B9D` (low byte `0x05` or `0x10` also selects protocol variants) |
| `0x801738` | flash read: sends `[0x03, 0x00, addr_hi, addr_lo]`, reads `len` bytes |
| `0x8017B0` | writes `0x06`, `0xC7`, waits, then reads the whole 64 KiB and checks every byte is `0xFF` |
| `0x801888` | programs a `0x100`-byte block: sends `[0x06]` then `[0x02, 0x00, addr_hi, addr_lo] + 0x100 data`, then reads it back and compares |
| `0x801980` | sector/chip erase preparation: sends `0x06` then `[0xD7, 0x00, addr_hi, addr_lo]` for protocol generation 1, otherwise up to 16 iterations of `[0x81, 0x00, addr_hi, addr_lo]` with `addr` stepping by `0x100` |
| `0x801A80` | detects/caches the chip/protocol variant using `0xAB` |
| `0x801B20` | top-level program loop: for every 4 KiB boundary calls the erase helper, then programs 256-byte blocks sequentially from the supplied image buffer, retrying a failed block up to 10 times |

Commands seen in the mailbox protocol (subject to further verification): `0x05` status, `0x06` mode prefix, `0x01` enter programming mode, `0xC7` bulk erase, `0xD7`/`0x81` erase, `0x02` page program, `0x03` read, `0xAB` identify. The updater writes the 64 KiB flash image at `0x80CFB0` unchanged; there is no flash decryption in this code.

### 3.3 Observed 512 KiB Modbo 5.0D layout (`MODBO50.BIN`)

| Range | Size | Observation |
|---|---:|---|
| `0x00000..0x00FFF` | 4 KiB | Plaintext `FF FF "Infinity v1.93"` header, then encrypted/obfuscated data |
| `0x01000..0x09FFF` | 36 KiB | Fixed high-entropy core; identical across Matrix 1.93, Modbo 4.0 and Modbo 5.0 |
| `0x0A000..0x0A3FC` | ~1 KiB | Version/build-specific obfuscated block |
| `0x0A400..0x0DFFF` | ~15 KiB | Erased (`0xFF`) |
| `0x0E000..0x0EFFF` | 4 KiB | Boot-logo area. Retroteck's Modbo5 guide identifies a 128x32 256-gray BMP at `0xE000..0xEFFF` (shown upside down; first palette entry transparent). `Matrix Infinity 1.93` and `MODBO50.BIN` have identical logo data here; the image embedded in the official 1.93 updater has `0xFF` in this range |
| `0x0F000..0x0F4FF` | 1.25 KiB | Erased |
| `0x0F500..0x0F5E8` | ~0xE8 | **Plaintext R5900 stage-1 stub** (see below) |
| `0x0F5E9..0x0FFFF` | — | Erased |
| `0x10000..0x1FEFF` | ~63.75 KiB | Second 64 KiB bank, erased in `MODBO50.BIN` |
| `0x1FF00..0x1FFE8` | ~0xE8 | Copy of the plaintext stage-1 stub |
| `0x20000..0x5DFFF` | ~248 KiB | Extra obfuscated/encrypted region unique to the 5.0 image. Starts with header `08 01 10 00 98 71 0E 00 29 36 01 00 00 00 10 00`, then `F9 7F 45 4C 46 01 ...` (an ELF-like header embedded after byte `F9`), but the rest is not a valid plaintext ELF. Purpose not identified yet |
| `0x5E000..0x7FEFF` | — | Erased |
| `0x7FF00..0x7FFE8` | ~0xE8 | Third copy of the plaintext stage-1 stub |

Notes:

- A file called `Modbo 50D SY25Q40Z-25Q40.bin` differs from `MODBO50.BIN` only in the second bank (`0x10000..0x1FFFF`), including the stub area. Both are plausible 5.0D images; keep them as separate samples.
- `Infinity 2.0 (Clone) GD25Q40.bin` repeats a 32 KiB block eight times, consistent with a dump taken with an address line not toggling. Do not treat it as an eight-bank layout.
- The `0x20000` region is the most interesting unsolved part: it is present only in the 512 KiB Modbo 5.0 images, not in the 64/128 KiB Matrix 1.93/Modbo 4.0 images, and its header/ELF-looking start suggests an additional firmware or menu image. Confirm by extracting it from a physical 5.0D and by comparing 5.0D variants.

### 3.4 Plaintext stage-1 stub

The stub at `0xF500`, `0x1FF00` and `0x7FF00` is ordinary R5900 code:

- saves the caller's `ra`;
- sets `t0 = 0x00100000` as the destination in EE RAM;
- calls the mailbox routine at `+0x80` with `0xA000`;
- reads bytes from the mailbox using commands `0xA103` (first byte) and `0xA100` (subsequent bytes), XORing each byte with a rolling `0x2D` key (then `XOR 0xA7`, with `t0` mixed in);
- writes the result to EE RAM, checks a rolling accumulator every 1 KiB boundary, and after a successful transfer calls `0x2AC0`, `0x2A80`, then jumps to `0x00100020`.

The mailbox routine writes `0x4D`, then the command high/low bytes, to `0x1FC00000` and polls the response at `0x1FC006F8/FA`. This is the same mailbox as the updater. It means the PS2 does **not** read decrypted data directly from the SPI flash; it asks the modchip through the BIOS-bus mailbox. The chip's FPGA/CPLD is the component that knows how to translate those commands into flash operations and decryption.

## 4. What it would take to decompile the main firmware

1. **Use a physical Modbo 5.0D as a decryption oracle.** The stub already gives the command sequence for the first stage: `0xA000`, then `0xA103` / `0xA100` reads, then `0xA001`. A small RP2040/FPGA test harness that acts as the PS2 BIOS-bus master could send those commands to the chip and capture the returned bytes, giving the decrypted stage-1 payload without needing a PS2. To get the full firmware, the next-stage mailbox commands (or booting the chip through reset with the stub running on a PS2 and capturing the bus) would be needed. This is likely the fastest route with chips on hand.
2. **Dump the FPGA/CPLD configuration.** Original Matrix boards use an Actel APA075 (ProASIC Plus, flash-based FPGA). If the security fuse is not set or a clone uses a readable CPLD/FPGA, a JTAG dump plus reverse engineering could reveal the decryption logic. No Matrix/Modbo FPGA bitstream is in the archive; identify the actual chip on the 5.0D PCB first.
3. **Cryptanalysis of the flash images.** The fixed core is identical across versions, so a static-key stream/block cipher or a fixed compressed format is likely. Known plaintext exists for the banner, logo BSS, and plaintext stub, but no plaintext of the core is available yet. This is the least attractive route without more samples/oracle output.
4. **Search for leaked sources/keys.** No public leak was found in the archive, 78edu's repository, or web/code searches. The 78edu README asks for exactly this information; its author also considers the encryption unsolved.

See [matrix-key-strategy.md](matrix-key-strategy.md) for the proposed next experiments: first test whether the plaintext stage-1 loader can be hijacked without touching the encrypted core, then use a real PS2 + flash emulator + logic analyzer as a chosen-input decryption oracle if needed.

Once decrypted, the main firmware can be decompiled with the same Ghidra 10.4 + `ghidra-emotionengine-reloaded` workflow used for DMS3 (`r5900:LE:32:default`). The updater decompilation in this note used that combination successfully.

## 5. MMCE boot and Crystal Chip v5

### 5.1 Crystal Chip v5 implementation

`SRC/OSDPAY.S` in `saildot4k/Crystal-Chip-R34-v5` has build-time `BOOT_DEV` choices. For MMCE (`BOOT_DEV=4` / `5`):

```asm
DW txtROM0_XSIO2MAN, txtROM0_XMCMAN, txtMC0_FILEXIO, txtMC0_MMCEMAN, txtBM_ELF
argc_boot: DW 5
txtBM_ELF: DB "mmce0:/BM/BM2.ELF",0        ; or mmce1:
txtMC0_MMCEMAN: DB "-m mc0:/BM/SHARED/MMCEMAN.IRX",0
```

It is invoked through `moduleload` (`LoadExecPS2("moduleload", argc_boot, args_boot)`) from the OSD hook. The Crystal Chip readme calls this experimental and says the SD card must be exFAT formatted with a `BM/` directory. The needed driver `MMCEMAN.IRX` and boot manager files live on the memory card in that tree.

### 5.2 What fruitchip already has

- `fruitchip-fw-apps/CMakeLists.txt` builds **both** `ps2bbl_mx4sio.elf` (`make packed MX4SIO=1`) and `ps2bbl_mmce.elf` (`make packed MMCE=1`).
- `fruitchip-fw-apps/build_apps_partition.py` puts `PS2BBL (MX4SIO)`, **`PS2BBL (MMCE)`**, `OSDMenu` and `PS2Link` in the app partition.
- `OSDMenu` itself supports launching apps from MMCE/SD2PSX-type devices and HDD/USB paths. So MMCE boot is already present in the upstream firmware as an app, without any Crystal Chip code.

### 5.3 If we want Crystal Chip-style automatic MMCE boot

Add it as a first-class Open-DMS boot target rather than porting Crystal Chip code:

1. In the loader/menu, add an "MMCE" target analogous to the existing OSDSYS/app entries. Load the MMCE driver (a clean-room/PS2SDK-compatible `MMCEMAN.IRX` or the one already used by OSDMenu/PS2BBL) using `rom0:XSIO2MAN`, `rom0:XMCMAN`, `FILEXIO.IRX`, then `LoadELFFromFile("mmce0:/...")` or `moduleload` with the same arguments.
2. Add an autoboot/default-boot option and a button shortcut if desired.
3. Test against an MMCE device (SD2PSX, MemCard Pro 2, PSXMemCard Gen2) on a V7/V8 and a slim; keep the existing PS2BBL (MMCE) and OSDMenu entries as fallbacks.
4. Do not copy Crystal Chip's GPL-2.0-only `OSDPAY.S`/`BM` code into this GPL-3.0 fork; use its behavior as a reference only.

The current PS2BBL (MMCE) and OSDMenu paths may already satisfy the requirement with zero new C code; the remaining work is verification and, if desired, menu/autoboot integration.
