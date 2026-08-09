One Intellivision cartridge containing an RP2040 (cart bus emulation, per upstream PiRTO II) and
an ESP32-S3-WROOM-1-N16R8 (FujiNet client), linked internally over USB instead of an external
cable, with an on-board microSD slot and two USB-C ports for flashing. See
`~/.claude/plans/can-we-extend-the-goofy-haven.md` for the full design plan and rationale, and
`HARDWARE-PROVENANCE.md` for license status before sharing anything from this directory.

## Status

Schematic/PCB/enclosure design **not started in the KiCad/FreeCAD GUI yet** — this repo currently
holds the project scaffold (copied from upstream PiRTO II) and the specification below, which is
detailed enough to build the schematic from directly. See "What's left" at the bottom.

## RP2040 pin map (unchanged from upstream firmware — do not renumber)

| GPIO | Function | Notes |
|---|---|---|
| 0-7 | D0-D7 | CP-1610 data bus, low byte, bidirectional |
| 8-15 | D8-D15 | CP-1610 data bus, high byte, bidirectional |
| 16 | BDIR | cart bus control |
| 17 | BC2 | cart bus control |
| 18 | BC1 | cart bus control |
| 19 | MSYNC | input, pull-down; high = console powered |
| 20 | RST | output; drives Q1 base -> console RESET (cart pin 12) |
| 22 | FUJI_SELFTEST_TRIGGER | input, pull-up; ground to fire a test FujiBus transact from MSC mode |
| 25 | LED | onboard indicator -> optical fibre pipe in shell |
| 28 | UART0 TX | debug console, 115200, TX-only (no RX pin defined in firmware) |
| — | USB D+/D- | native RP2040 USB PHY -> mux (see below), **not** a numbered GPIO |
| — | SWCLK/SWDIO/GND | bring to exposed pads/Tag-Connect footprint; only recovery path with no module to reflash externally |

Source of truth: `~/Workspace/fujinet-firmware/pico/intellivision/firmware/inty_cart.c:44-122`.
Any layout change must be checked against that file, not just this table.

## ESP32-S3 pin map (reused verbatim from the Freenove CAM pinmap already in fujinet-firmware)

| Signal | GPIO |
|---|---|
| SD_CS | 41 |
| SD_SCK | 39 |
| SD_MISO | 40 |
| SD_MOSI | 38 |
| UART0_TX (to CH343P) | 43 |
| UART0_RX (to CH343P) | 44 |
| USB host D- | 19 |
| USB host D+ | 20 |
| Status LED (WS2812) | 48 |

Source: `~/Workspace/fujinet-firmware/include/pinmap/fujiversal-rs232.h`. GPIO33-37 are consumed
by octal PSRAM on the N16R8 part and must be left unconnected/unrouted under the module.
Card-detect (`PIN_CARD_DETECT`) is `GPIO_NUM_NC` in firmware — do not wire a CD switch.

## USB topology

```
USB-C A ──CC pulldowns──> CH343P ──> ESP32-S3 UART0 (GPIO43/44), DTR/RTS -> EN/GPIO0 autoreset
                                      (S3 native USB stays permanently in HOST mode)

USB-C B ──CC pulldowns──┐
                         ├──> TS3USB221A mux ──> RP2040 native USB D+/D-
S3 GPIO19/20 (host) ─────┘         ^
                              SEL <- SW2 (slide switch, pulled to RUN by default)
                              OE  <- tied active
```

- **RUN** (default): RP2040 D+/D- -> S3 GPIO19/20. This is the FujiBus link (RP2040 = USB device,
  S3 = USB host via `ACMChannel.cpp`) — entirely internal, no cable, no external power needed on
  this leg.
- **FLASH**: RP2040 D+/D- -> USB-C B, for BOOTSEL/UF2 flashing and USB-MSC ROM loading from a PC.
- Port A is independent of the mux; it's always available to flash/monitor the S3.
- No VBUS crosses the RP2040<->S3 internal link — attach detection is via the RP2040's D+
  pull-up, same as any USB device/host pair. Port B's VBUS feeds only the power OR, not the S3.

## Power

```
console +5V (cart pin 43) ─┐
USB-C A VBUS ───────────────┼─ Schottky OR ─> VIN (470uF) ─> 3.3V buck (>=1.5A) ─> 3V3 rail
USB-C B VBUS ───────────────┘                                  (220uF + 10uF + 100nF at S3 VDD)
```

Preserves the original PiRTO II design intent (D1's job: no back-feed into the console) while
adding the two USB legs for bench bring-up so the board isn't dead outside the console.

**Open item — must be measured before finalizing regulator/cap sizing (Phase 0 of the plan):**
console 5V rail headroom under load, on each target console variant. Estimated draw ~80 mA
average / ~400 mA peak at 5V (WiFi TX bursts dominate); not yet verified against real hardware.
Record results in this file once measured.

## Enclosure

Two zones: the lower insertion tongue is dimensionally frozen at the upstream PiRTO II profile
(58.19 x 77.54 mm board, 44-pin edge at the same origin); the upper body grows from ~17 mm to
clear the second MCU, SD slot, and two USB-C connectors stacked across both PCB faces. Exact
growth is gated by a console cart-bay clearance measurement (Phase 0, not yet taken).

## What's left (needs KiCad/FreeCAD GUI + bench hardware — not done in this pass)

1. Measure console 5V headroom and cart-bay clearance (Phase 0) — physical hardware, user must do this.
2. Draw the four schematic sheets in the KiCad GUI against the pin maps and topology above.
3. 4-layer PCB layout, DRC/ERC clean, gerbers + BOM/CPL with real LCSC part numbers (draft BOM in
   `BOM-draft.csv`).
4. FreeCAD enclosure rework from `3DModel/PiRTOII/PiRTOII_Cart.FCStd`, tongue-only fit-check print
   before committing to full shells.
5. Firmware: `firmware/myboard.h` flash clkdiv 4 -> 2 for W25Q128JV; stale README ROM claim fix
   (both in the fujinet-firmware tree, tracked separately from this hardware repo).