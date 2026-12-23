# 125 kHz RFID Reader / Cloner

A small USB-C board that reads low-frequency (125 kHz) access tags and writes their ID onto a blank writable tag. Built around the **EM4095** analog RF front end and an **ATmega32U4**.

> **Use on your own tags only.** Reading and copying badges you own (or have written permission to test) is legal in Canada. Copying someone else's badge to get into a place you aren't allowed is not. This is a learning and portfolio board.

**Status:** planning. Design-only (KiCad 10), not built yet.

## What it does
1. Hold a tag (EM4100 / HID-prox style) near the coil. The board reads its ID and prints it over USB serial.
2. Swap in a blank **T5577** or **EM4305** tag and send `clone`. The board writes the same ID onto it.

## Why this board
My other boards are digital radios at 433 MHz and 2.4 GHz. This one is an **analog front end at low frequency**: a tuned coil that powers a passive tag by induction and listens to it talk back by loading the field.

## Block diagram
```
USB-C ── PTC fuse ── ESD ──┬── 5 V ── ATmega32U4 ── USB serial to PC
                           │              │  ▲
                           │         MOD, SHD  DEMOD_OUT, RDY/CLK
                           │              ▼  │
                           └── 5 V ──── EM4095 ──── LC tank (hand-wound coil + tuning cap)
                                                          ))) 125 kHz field ))) tag
```

See [docs/plan.md](docs/plan.md) for the parts list and design decisions.

## Repo layout
- `hardware/` KiCad project
- `firmware/` ATmega32U4 code (later)
- `fab/` Gerbers, BOM, placement files
- `docs/` plan, images, schematic PDF
