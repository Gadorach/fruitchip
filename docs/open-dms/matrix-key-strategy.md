# Reusing Modbo 5.0D / Matrix hardware with custom firmware

**Status:** strategy note for experiments on physical chips. No hardware results yet.

## 1. Bottom line

The instinct to probe the chip with patterned images is sound, but there is a faster first test:

1. **Do not assume the FPGA decrypts the whole image.** Three regions of the flash are plainly usable without decryption: the version banner at `0x0000`, the customizable logo at `0xE000`, and the ~0xE8-byte R5900 **stage-1 loader stub** at `0xF500` (also copied to `0x1FF00` and `0x7FF00`). The container is selective: the logo is user-replaceable in the field, so the FPGA can pass raw regions through.
2. **First try hijacking the plaintext stage-1 stub** to load our own code from an erased/raw flash bank or another device. If the FPGA executes that stub raw, no flash key is needed: the original FPGA keeps doing BIOS/CDVD/SCEX patching, and our open PS2-side loader/menu runs instead of the proprietary one.
3. **Only if the stub is transformed or checked**, fall back to the patterned-image oracle. It is a good plan, with two corrections:
   - It is a **chosen-input decryption/transform oracle** (flash bytes in, decrypted bytes out), not a chosen-plaintext encryption oracle. For the simple stream/obfuscation ciphers likely used in this generation of hardware, that is enough: `keystream = input XOR output`.
   - Do not begin by emulating a whole PS2. Use a **real PS2 as the bus master**, a socketed flash or SPI flash emulator for quick image swaps, and a logic analyzer on the BIOS bus. Emulate/replay the PS2 only after the protocol is understood.

## 2. Why the whole image is probably not encrypted uniformly

From the dump comparison in [matrix-modbo-notes.md](matrix-modbo-notes.md):

- `0x0000..0x000F`: `FF FF "Infinity v1.93"` is plaintext.
- `0xE000..0xEFFF`: the boot logo is user-replaceable (Retroteck's Modbo5 guide documents the format and offset); this region is raw on the FPGA.
- `0xF500..0xF5E8`, `0x1FF00..0x1FFE8`, `0x7FF00..0x7FFE8`: the stage-1 loader is plaintext and identical in Modbo 4.0 and Modbo 5.0.
- `0x1000..0x9FFF`: high-entropy core is byte-identical across Matrix Infinity 1.93, Modbo 4.0 and Modbo 5.0, so the transform is deterministic. The version-specific differences are confined to the header, a ~1 KiB block at `0xA000`, the logo, and the plaintext stub.

Two possible container models fit this:

- **Selective encryption:** the FPGA decrypts specific payload blocks and passes logo/stub/header through raw. In that case, patching the stub works directly.
- **Whole-image stream/container transform:** the plaintext stub is only plaintext because the transform is not applied to that region (or because the FPGA copies it with a separate raw read path). Even here, the raw path for stub/logo is evidence that some flash is consumed without decryption.

The three stub copies are worth testing separately. The first bank's stub is at `0xF500`; the copy in the second bank is at `0x1FF00` and the top-of-flash copy at `0x7FF00`. The `SY25Q40Z` variant has the second-bank stub at `0x1FF00` erased (and only a few bytes elsewhere in that otherwise blank bank) and is still a plausible Modbo 5.0D image, so `0x1FF00` is probably not required for normal boot. The active copy for a 512 KiB image is likely `0xF500` (or `0x7FF00` on a different bank-selection path); verify by experiment.

## 3. Path A - hijack the plaintext stage-1 loader (try this first)

### 3.1 Confirm the stub is executed raw

Use a socketed flash, a flash image emulator, or one sacrificial chip. Make the smallest possible marker change to one stub copy at a time, leaving the encrypted firmware untouched:

- Change `ori a0,zero,0xA000` at the stub entry to a different mailbox command (e.g. `0xA123`) and watch the BIOS bus. If the chip emits the changed command, the stub is definitely executing as modified.
- Or replace its first instruction with a jump to itself (`b .`) / `break` and see whether the PS2 hangs at the expected stage. A hang alone is ambiguous; a changed mailbox transaction is better evidence.
- Or change the rolling XOR constant `0x2D` at `0x7FF14` to another value and see whether the decrypted stage-2 becomes invalid. This proves the literal in flash affects execution.

If the console boots and the mailbox traffic changes as expected, the raw path is confirmed.

### 3.2 Determine how much is copied and where it goes

- The stub is about `0xE8` bytes. Test whether bytes beyond its end (`0xF5E9+`) are copied/executed by placing a marker or small code extension there.
- The stub loads 1 KiB to EE `0x00100000` and jumps to `0x00100020`. If we can replace the stub, we can instead have it load a larger second stage from a raw flash region into EE RAM and jump to it.
- The erased second bank (`0x10000..0x1FEFF` in `MODBO50.BIN`) is ~64 KiB of free flash. The extra 248 KiB region (`0x20000..0x5DFFF`) may also be usable if the FPGA does not interpret it during boot. Start with the erased bank.

### 3.3 Build a tiny raw-flash loader

The updater already documents a raw flash-read command over the same mailbox (see `FUN_00801738` in [matrix-modbo-notes.md](matrix-modbo-notes.md)):

```text
write prefix 0x06 (as the updater does before flash operations)
write 4-byte header [0x03, 0x00, addr_hi, addr_lo]
read N raw bytes
```

Also try the direct form without `0x06` first. Two outcomes:

- **Raw read works from the boot context:** make the patched stage-1 stub copy our stage-2 from `0x10000` (or wherever we put it) to EE RAM and jump to it. This bypasses the FPGA's payload decryption entirely. Stage-2 can be a full open PS2-side firmware (fruitchip-style menu/loader, MMCE boot, settings, updater).
- **Raw read is only available in programming mode:** the tiny stub can send `0x06`/`0x01` and then the raw-read sequence, or it can use PS2 BIOS/IO syscalls to load our stage-2 from memory card/disc instead. If the ~0xE8-byte size is too small for that, test whether the FPGA copies a larger fixed region from the stub area.

### 3.4 Keep the FPGA hardware features

If the original encrypted core stays in place, the FPGA still provides the DMS3/Matrix-style hardware functions:

- BIOS-bus boot hook / reset handling;
- CDVD authentication/book-type patching;
- SCEX generation;
- its flash/mailbox interface.

Our PS2-side firmware can send the documented mode/control commands to enable or disable those blocks (the Crystal Chip `OSDPAY.S` control patterns are a behavioral reference). That gives a practical "open firmware on the existing Modbo/Matrix hardware" platform even before the flash cipher is solved. The long-term clean-room hardware can then replace the FPGA later.

### 3.5 Risks

- The FPGA may validate a checksum or signature over the stub before executing it. A marker change will fail and the PS2 will not reach the modified mailbox transaction. Fall back to Path B.
- The stub may be copied by the FPGA from a different hidden offset than the ones visible in the dump. Try all three copies and compare the behavior.
- Writing to the erased bank must not clobber fields the FPGA reads at boot (logo, bank header, stub, or any checksum areas). Keep a known-good image and a recovery path before testing.
- A modified stub that hangs early is harmless to the chip but can look like a dead console; use a current-limited/test console and keep a backup flash.

## 4. Path B - chosen-input decryption oracle

### 4.1 What it is

Let `C` be the bytes stored in flash and `Y` the bytes the chip returns through the mailbox for the boot stream. For a given flash position `i`, the transform might be:

- **Stream/position cipher:** `Y_i = C_i XOR K_i` (keystream at each position). Then `K_i = C_i XOR Y_i` directly from one valid capture, or from any patterned image.
- **Compression plus stream cipher:** `Y = Encrypt(Compress(P))`. The oracle gives compressed plaintext bytes, not raw P; you must also understand the compression format, but chosen inputs still expose the keystream.
- **Block cipher in ECB:** `Y_block = D_K(C_block)` per block. You can query decryptions but cannot easily produce an arbitrary plaintext block without inverting D_K. You would need a codebook, key extraction, or the FPGA bitstream. ECB would show no chaining/avalanche across block boundaries.
- **Block cipher in CBC/CTR/OFB/CFB:** CTR/OFB/CFB behave like a stream cipher from the attacker's viewpoint (keystream can be recovered by chosen input). CBC is malleable if you can tolerate a corrupted preceding block; a decryption oracle can still craft arbitrary plaintext in block `i` by setting `C_{i-1} = P_i XOR D_K(C_i)`. True ECB is the hard case.

For this era of hardware, a simple LFSR/rolling/stream obfuscation is much more likely than a modern block cipher. The DMS3 FPGA used a 16-bit LFSR stream cipher; Matrix/Modbo may use something comparable.

### 4.2 Recommended bench setup

1. **Real PS2 host first.** Use a V7/V8 with a Modbo 5.0D installed and the flash in a socket/adapter, or an SPI flash emulator on the P25D40H pads. Do not start by emulating a full PS2 boot.
2. **Logic analyzer on the BIOS bus** (data `D0..D7`, `/CE`, `/OE`, and `/WE` if available). Decode the mailbox traffic at `0x1FC00000` and responses at `0x1FC006F8/FA`. The stage-1 stub writes/reads those addresses; the returned bytes appear on the BIOS data bus.
3. **Or emulate the PS2 BIOS-bus master later.** Once the boot transcript is captured, an RP2040/FPGA can replay the reset/sync/BIOS cycles and the mailbox commands against the chip alone. This gives faster automated queries than rebooting a console, but is a second step.
4. **Flash emulator or socket** so images can be changed without soldering. A 512 KiB P25D40H is SOIC-8; a socket/clip or an RP2040 SPI flash emulator is enough for first tests.

### 4.3 Experiment sequence

**Step 1 - valid image capture**

Capture a normal boot with the stock `MODBO50.BIN`. Parse the first mailbox data burst (the stage-1 stub reads 1 KiB to EE `0x100000`). Keep both the raw chip responses and the post-XOR bytes the stub writes; the stub's rolling XOR (`0x2D` initial key, XOR `0xA7`, with address mixing) is known from its disassembly and can be removed.

Try to map the 1 KiB response to flash offsets by XORing it with every candidate 1 KiB window of the flash image and testing for a simple keystream (constant, short period, low linear complexity via Berlekamp-Massey, or repeating pattern). If the transform is a stream cipher over a contiguous region, one offset should stand out. If the output starts with an ELF header or recognizable R5900 code, that is the decrypted stage-2 payload.

**Step 2 - differential flips**

Keep the image valid and change one byte/bit at a time in selected regions. Do not replace the whole image with random data; the boot may abort before it reaches the oracle. Start with:

- a block whose change you expect not to be checked early (e.g. parts of `0x20000..0x5DFFF` or unused logo data) to see whether it affects the response;
- one bit/byte in each candidate encrypted region (`0x1000`, `0x2000`, ...), then locate the blocks whose changes affect the returned 1 KiB;
- if the first 1 KiB output changes, record where and how much.

Classification table:

| Observation | Likely transform | Next step |
|---|---|---|
| one input byte change affects exactly one output byte at a fixed relative position | stream cipher / XOR / byte substitution | recover `K = C XOR Y` over the mapped range; verify with a second image |
| change affects a small bounded group / interleaved bytes | LFSR/stream with bit/word packing, or compression | try bit-order/bit-offset alignments; run LFSR recovery (Berlekamp-Massey) and check offset mapping |
| change affects a fixed-size block with avalanche across that block, no cross-block propagation | block cipher (ECB) or block compressor | measure block size; if compression, identify format before worrying about key |
| change propagates through all following blocks | CBC/chained cipher or compressor | test whether changing `C_i` with `C_{i-1}` adjusted gives controllable plaintext; recover chaining structure |
| change causes no response / boot abort | CRC/signature/structural validation or wrong region | find a region that reaches the oracle first; preserve header/stub; test unused blocks |

**Step 3 - recover/generate the whole image**

- If XOR/stream/LFSR: recover enough keystream bits for the whole firmware region, reconstruct the generator, verify predicted output on an independent image, then encrypt custom firmware (`C = P XOR K`). Keep the original plaintext/raw areas (logo/stub) in their expected format.
- If the stage-1 stub is raw and only a 1 KiB decrypted sample is available per boot, use the decrypted stage-2 code to learn the mailbox commands that read the remaining blocks, then replay those commands through your bus master to dump/query the entire firmware. Alternatively, capture the complete valid-boot mailbox stream with the logic analyzer.
- If block cipher: determine mode. CTR/OFB/CFB → keystream; CBC → chosen-ciphertext malleability. If true ECB, a chosen-ciphertext oracle is not enough for arbitrary custom code; move to FPGA bitstream extraction or key recovery.

### 4.4 What patterned images should look like

Once the oracle is working and the checked/used regions are known:

- Use a **valid base image** and replace one block/region with a pattern (`00`, `FF`, `55`, `AA`, incrementing bytes, single-bit masks). Preserve header, stub, and any checksums the chip validates.
- Query the same pattern at multiple positions to detect address dependence, chaining and block boundaries.
- For LFSR candidates, capture at least a few hundred bytes of keystream and run Berlekamp-Massey; if the linear complexity is small (< 64-128), the taps/seed can be reconstructed and used to predict the rest. If the key is a rolling byte/word add/xor, fit the recurrence from the delta patterns.
- Watch for **bit ordering** (LSB-first/ MSB-first) and **word grouping** (8/16/32-bit) in the result; try the common combinations when correlating input vs output.

## 5. Parallel route - FPGA configuration

If the stub is validated or the oracle turns out to be a true block cipher, the fallback is the FPGA itself:

- Original Matrix boards use an **Actel APA075** (ProASIC Plus, flash-based). The configuration is internal, not in the P25D40H. Old Actel tools (Libero/FlashPro) and the device's JTAG interface would be needed; FlashLock/security may block readback.
- Modbo 5.0D clones may use a remark-free equivalent or a different programmable device. Read the **JTAG IDCODE** and package/pinout; if it is a readable CPLD/FPGA, dump the bitstream and reverse the decryption logic directly. If not readable, a decap/x-ray may identify the die, but that is destructive.
- The archive does not contain a Matrix/Modbo FPGA bitstream, only SPI flash dumps.

## 6. Recommended order of work

1. Socket or emulate one P25D40H on one sacrificial Modbo 5.0D; keep at least one stock chip untouched.
2. **Path A test:** marker change in the `0xF500` stub (then `0x1FF00`/`0x7FF00` if needed), observe BIOS-bus mailbox. If it executes raw, build the tiny raw-flash loader and put open PS2-side firmware in the erased bank. This is the cheapest path to custom firmware and does not require the flash key.
3. **If Path A fails:** capture the valid-boot mailbox stream, strip the stub XOR, and map the 1 KiB response to flash. Then run differential flips with a flash emulator to classify the transform.
4. In parallel, read the main chip's JTAG ID / attempt config readback to keep the bitstream route open.
5. Once the transform is known and verified on an independent image, re-encrypt custom firmware and stage it in the original flash layout; only then consider replacing the original encrypted core.

The most important measurement is the first one: **whether the plaintext stage-1 stub is executed raw**. It determines whether this is a bootloader-hijack problem (easy) or a cipher-recovery problem (also feasible, but more bench work).
