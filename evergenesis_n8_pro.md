# Evergenesis N8 Pro (EverDrive N8 v1.25 — SD-card data-loss defuse)

## What this is about

I bought an "Evergenesis N8 Pro" which seems to be a EverDrive N8 Clone. Updating 
it with the official nesos v1.25 wiped the SD card without warning. Looking into 
why, I found that the firmware checks the cartridge's flash chip and, on a "foreign"
one, overwrites sector 0 and erases the flash. This I did not like very much ... 

This documents that behaviour and how to disable it on a copy you own.

The EverDrive N8 firmware (`nesos`) contains an anti-clone check. Starting with
version 1.24, when a game is launched the firmware reads the CFI identification
of the cartridge's flash chip. If the chip is one it considers "foreign", it
does two destructive things before returning:

1. it overwrites **sector 0 of the SD card** (the MBR / boot sector) with a
   block of RAM garbage, and
2. it issues a **chip-erase** command to the cartridge flash.

The result is a corrupted, seemingly dead SD card. This is not documented and
happens without warning or confirmation. The purpose of this note is to make
that behaviour visible and to let owners of affected hardware disable it on
firmware **they already possess**.

This concerns a real device: an "Evergenesis N8 Pro" clone that ships a modified
Krikzz firmware and triggers exactly this routine when updated with the official
v1.26 download.

## Scope

- This describes the firmware behaviour and provides a script that changes four
  bytes in a copy of `OS.BIN` that you supply yourself.
- It does **not** distribute Krikzz firmware. Download `nesos` from the official
  source (krikzz.com) and run the script against your own copy.
- Only `OS.BIN` **v1.25** is targeted (SHA-256 below).

## The four bytes

`OS.BIN` is 6502 code; the CPU address is the file offset + `0x2000`.

| Offset | CPU | Change | Effect |
|---|---|---|---|
| `0x9733` | `$B733` | `A9 AA` → `A9 2A` | clone flag `$052C` is never set (device-ID path) |
| `0x976B` | `$B76B` | `A9 AA` → `A9 2A` | clone flag `$052C` is never set (CFI-fingerprint path) |
| `0x978A` | `$B78A` | `AD` → `60` | the kill routine returns immediately (`RTS`) |
| `0x652A` | `$852A` | `A9 10` → `A9 F0` | flash chip-erase command becomes read/reset (no effect) |

The first two make the detection always report "genuine"; the third neutralises
the routine that writes to the SD card and erases the flash; the fourth makes the
erase command itself harmless as a fallback. File size and every other function
stay identical.

## Usage

Download [nesos-v1.25.zip](https://krikzz.com/pub/support/everdrive-n8/original-series/OS/nesos-v1.25.zip)


```bash
patch.py OS.BIN
```

Patches in place, no options, no backup — make a copy first. The script checks
the SHA-256 before touching anything and aborts on any mismatch.

Exit codes: `0` ok · `1` file missing or not a match.

## Checksums (SHA-256)

| File | Hash |
|---|---|
| OS.BIN v1.25 original | `1d37aaf6000505d1e35d4791fd02afa73491cc59856ab75aaffa32dc1f6f3268` |
| OS.BIN v1.25 patched | `cd7dba5e6e8a2a119dc8a66adf82aba3403b22bb2a74ea772c38d7bf49137422` |

## Installation

`OS.BIN` lives in the `EDFC` folder in the root of the SD card. Copy the patched
file to that same place (`EDFC/OS.BIN`) and leave the rest of the `EDFC` folder
(`MAPS/`, `MAPROUT.BIN`, `SAVE/`) unchanged.

## Note

The offsets and byte values above are facts about the firmware's behaviour, not
Krikzz code. Newer official releases no longer contain this routine.


## The patch program itself. 

```python
#!/usr/bin/env python3
"""
patch.py <OS.BIN> -- defuses the anti-clone killswitch in EverDrive N8
OS.BIN v1.25, in place.

The offsets are absolute file positions, so the file is identified by SHA-256
and the script aborts on any mismatch.
"""

import hashlib
import sys
from pathlib import Path

SHA256_V125 = "1d37aaf6000505d1e35d4791fd02afa73491cc59856ab75aaffa32dc1f6f3268"

# file offset (CPU address = offset + 0x2000), patch bytes, description
PATCHES = [
    (0x9733, b"\xA9\x2A", "$B733  LDA #$AA -> LDA #$2A   clone flag $052C stays harmless (device ID)"),
    (0x976B, b"\xA9\x2A", "$B76B  LDA #$AA -> LDA #$2A   clone flag $052C stays harmless (CFI fingerprint)"),
    (0x978A, b"\x60",     "$B78A  LDA $052C -> RTS       kill routine returns immediately"),
    (0x652A, b"\xA9\xF0", "$852A  LDA #$10 -> LDA #$F0   flash chip erase -> read/reset (no effect)"),
]

if len(sys.argv) != 2 or sys.argv[1] in ("-h", "--help"):
    sys.exit(__doc__.strip())

path = Path(sys.argv[1])
if not path.is_file():
    sys.exit("Error: %s does not exist." % path)

data = bytearray(path.read_bytes())
digest = hashlib.sha256(data).hexdigest()

print("%s\nSHA256 %s" % (path, digest))

if digest != SHA256_V125:
    sys.exit("Aborted: not an unmodified OS.BIN v1.25")

for off, new, desc in PATCHES:
    print("0x%05X  %-5s -> %-5s  %s" % (off, data[off:off + len(new)].hex(" ").upper(),
                                        new.hex(" ").upper(), desc))
    data[off:off + len(new)] = new

path.write_bytes(data)

print("Written: %s\nSHA256 %s" % (path, hashlib.sha256(data).hexdigest()))
print("The firmware no longer writes to sector 0 and no longer erases the flash.")

```
