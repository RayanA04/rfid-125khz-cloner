# Design plan

## Blocks and why each exists

### 1. Antenna: the LC tank
A coil (L) and a capacitor (C) resonate at 125 kHz: `f = 1 / (2π√(LC))`. At resonance the coil current is large, so the field is strong enough to power a passive tag. The tag answers by switching a load on and off, which makes small amplitude changes in the coil voltage.

- Coil: **hand-wound**, about 0.7 to 1.5 mH (exact value comes from the EM4095 datasheet and the chosen cap). A PCB spiral would need too many turns and too much area for a small board.
- Board has pads or a 2-pin header for the coil, plus a footprint for the tuning cap (and a spare footprint in parallel to trim the tuning).

### 2. EM4095: RF front end
Makes the 125 kHz carrier, drives the coil, and turns the tag's amplitude changes into a clean digital signal.
- Outputs to MCU: `DEMOD_OUT` (tag data), `RDY/CLK` (carrier clock / ready).
- Inputs from MCU: `MOD` (briefly drops the field to write a tag), `SHD` (shutdown / sleep).
- Needs a few support parts (decoupling, demodulator and AGC caps, antenna series resistor). Values from the datasheet.
- Runs at 4.1 to 5.5 V, so it runs from USB 5 V directly.

### 3. ATmega32U4: decode and clone
Decodes the Manchester-coded tag ID from `DEMOD_OUT`, and writes it back through `MOD`. Native USB gives a serial port with no extra chip.
- Chosen because it is also a 5 V part, so it talks to the EM4095 with **no level shifting**. That keeps all the new learning on the analog side.

### 4. USB-C: power and serial
Same front end as the BadUSB stick: USB-C receptacle, 5.1 k CC resistors, PTC fuse, USBLC6 ESD.

## Draft parts
| Ref | Part | Package | Why |
|---|---|---|---|
| U1 | EM4095HMSO16 | SOIC-16 | 125 kHz read/write front end |
| U2 | ATmega32U4-AU | TQFP-44 | decode, clone, USB serial |
| L1 | hand-wound coil (~1 mH) | 2 pads / header | antenna |
| C_res | tuning cap (C0G/NP0) | 0805 or 1206 | sets 125 kHz resonance |
| J1 | USB-C receptacle (HRO TYPE-C-31-M-12) | SMD | power + data |
| F1 | 500 mA PTC | 1206 | overcurrent |
| D1 | USBLC6-2SC6 | SOT-23-6 | USB ESD |
| Y1 | 16 MHz crystal | 3225 | MCU clock (needed for USB) |
| — | EM4095 support caps + antenna series R | 0603 | datasheet values |
| — | MCU decoupling, UCAP, CC resistors, USB 22 Ω | 0603 | standard |
| D2 + R | status LED | 0603 | read / write feedback |
| SW1 | button | SMD | read / clone |
| J2 | 2x3 ISP header | 2.54 mm | load bootloader |

## Targets (for the review)
- Smaller than the BadUSB stick (43.6 x 22.5 mm), not counting the coil.
- ERC clean and every net self-checked before the first review.
- One decoupling cap per power pin, placed first.
- Matched USB pair, same number of vias on each line.
- Keep the noisy digital side away from the EM4095 demodulator pins and the antenna traces.

## Writable tags to buy
- T5577 (most common, very flexible)
- EM4305

## Datasheets
- EM4095: https://www.emmicroelectronic.com/sites/default/files/products/datasheets/4095-fs.pdf
- EM4095 app note (antenna design): https://www.emmicroelectronic.com/sites/default/files/products/datasheets/an604005_0.pdf
- LCSC part: https://www.lcsc.com/product-detail/C17203964.html
