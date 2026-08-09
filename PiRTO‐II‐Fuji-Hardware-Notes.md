One Intellivision cartridge containing an RP2040 (cart bus emulation, per upstream PiRTO II) and
an ESP32-S3-WROOM-1-N16R8 (FujiNet client), linked internally over USB instead of an external
cable, with an on-board microSD slot and a **single** USB-C port for flashing the ESP32-S3. See
`~/.claude/plans/can-we-extend-the-goofy-haven.md` for the full design plan and rationale, and
`HARDWARE-PROVENANCE.md` for license status before sharing anything from this directory.

## Status

Schematic/PCB/enclosure design **not started in the KiCad/FreeCAD GUI yet** — this repo currently
holds the project scaffold (copied from upstream PiRTO II) and the specification below, which is
detailed enough to build the schematic from directly. See "What's left" at the bottom.

**Revision note:** the earlier pass of this design used a USB mux and a second USB-C port so the
RP2040 could be flashed directly. That's gone. The RP2040 can be put into BOOTSEL
programmatically (`reset_usb_boot()`, `pico/bootrom.h`) via a mailbox doorbell, and — for recovery
when firmware is bricked or hung — the ESP32-S3 can force it into BOOTSEL in hardware by pulling
`QSPI_SS` low and pulsing RUN#. The RP2040 is then flashed over its internal USB link by a PICOBOOT
client running on the S3, sourcing the image from SD/TNFS. One connector, one fewer failure mode
(no mode switch to get wrong), smaller shell.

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
| 22 | FUJI_SELFTEST_TRIGGER | input, pull-up; ground to fire a test FujiBus transact |
| 25 | LED | onboard indicator -> optical fibre pipe in shell; also the `reset_usb_boot()` activity pin |
| 28 | UART0 TX | debug console, 115200, TX-only (no RX pin defined in firmware) |
| — | USB D+/D- | native RP2040 USB PHY -> **permanently wired** to ESP32-S3 GPIO19/20 (host) |
| — | RUN# | driven low by an S3-controlled transistor to reset the RP2040 (hardware BOOTSEL forcing) |
| — | QSPI_SS (BOOTSEL) | pulled low by a second S3-controlled transistor, mimicking the BOOTSEL button |
| — | SWCLK/SWDIO/GND | bring to exposed pads/Tag-Connect footprint; last-resort recovery path |

Source of truth: `~/Workspace/fujinet-firmware/pico/intellivision/firmware/inty_cart.c:44-122`.
Any layout change must be checked against that file, not just this table.

## ESP32-S3 pin map

| Signal | GPIO | Source |
|---|---|---|
| SD_CS | 41 | reused verbatim from Freenove pinmap |
| SD_SCK | 39 | " |
| SD_MISO | 40 | " |
| SD_MOSI | 38 | " |
| UART0_TX (to CH343P) | 43 | " |
| UART0_RX (to CH343P) | 44 | " |
| USB host D- | 19 | " (now a permanent internal connection, not a cable) |
| USB host D+ | 20 | " |
| Status LED (WS2812) | 48 | " |
| RP2040_RUN# (new) | TBD, pick from 4-18 | new `fujiversal-intv.h` pinmap |
| RP2040_BOOTSEL (new) | TBD, pick from 4-18 | new `fujiversal-intv.h` pinmap |

Freenove-reused rows: `~/Workspace/fujinet-firmware/include/pinmap/fujiversal-rs232.h`. The two
new rows need a new pinmap variant (`fujiversal-intv.h`) since the reference `fujiversal-rs232.h`
has no RP2040-control signals — see Phase 4 in the plan. GPIO33-37 are consumed by octal PSRAM on
the N16R8 part and must be left unconnected/unrouted under the module. GPIO26-32 are the S3's own
flash pins — also unrouted. Avoid strapping pins 0/3/45/46 for the two new signals.
Card-detect (`PIN_CARD_DETECT`) is `GPIO_NUM_NC` in firmware — do not wire a CD switch.

## USB / flashing topology

```
USB-C (single port) ──CC pulldowns──> SRV05-4 ──> CH343P ──> ESP32-S3 UART0 (GPIO43/44)
                                                     DTR/RTS -> EN/GPIO0 autoreset
                                       (S3 native USB stays permanently in HOST mode)

RP2040 D+/D- ───────────────────────────────────────────────> S3 GPIO19/20 (host, permanent)

S3 GPIO (RP2040_RUN#)      ──1 transistor──> RP2040 RUN, active low, Hi-Z when idle
S3 GPIO (RP2040_BOOTSEL)   ──1 transistor──> RP2040 QSPI_SS, active low, Hi-Z when idle
```

- **ESP32-S3 flashing**: the one USB-C port, via the CH343P bridge — standard `pio run -t upload`.
- **RP2040 flashing**: no external port at all. Two paths:
  1. **In-band doorbell** (normal path) — IntyBASIC or FujiNet-side code pokes a free mailbox cell
     (`fuji_mailbox.h` +0x1B..+0x1F); the RP2040 sees it in `fuji_mailbox_service()` and calls
     `reset_usb_boot(1u << 25, 0)`, which reboots straight into BOOTSEL/PICOBOOT over the existing
     internal USB link. Cooperative — requires working RP2040 firmware.
  2. **Hardware forcing** (recovery path) — the S3 drives `RP2040_BOOTSEL` low, pulses
     `RP2040_RUN#` low then releases both. This works even if the RP2040 is bricked or hung, which
     is what makes deleting the external port safe.
- Once in BOOTSEL, a PICOBOOT client on the S3 (new `lib/hardware/` code, second `usb_host` client
  alongside `ACMChannel`) writes a raw `.bin` read from SD/TNFS, then issues REBOOT. The existing
  `"ACM-reconnect"` task in `ACMChannel.cpp` reopens the CDC link automatically afterward.
- No VBUS crosses the RP2040<->S3 internal link — attach detection is via the RP2040's D+
  pull-up, same as any USB device/host pair.

## Power

```
console +5V (cart pin 43) ─┐
USB-C VBUS ──────────────────┼─ Schottky OR ─> VIN (470uF) ─> 3.3V buck (>=1.5A) ─> 3V3 rail
                                                                  (220uF + 10uF + 100nF at S3 VDD)
```

Preserves the original PiRTO II design intent (D1's job: no back-feed into the console) while the
one remaining USB leg keeps the board alive on the bench.

**Open item — must be measured before finalizing regulator/cap sizing (Phase 0 of the plan):**
console 5V rail headroom under load, on each target console variant. Estimated draw ~80 mA
average / ~400 mA peak at 5V (WiFi TX bursts dominate); not yet verified against real hardware.
Record results in this file once measured.

## Enclosure

Two zones: the lower insertion tongue is dimensionally frozen at the upstream PiRTO II profile
(58.19 x 77.54 mm board, 44-pin edge at the same origin); the upper body grows from ~17 mm to
clear the second MCU, SD slot, and the single USB-C connector across both PCB faces. Exact growth
is gated by a console cart-bay clearance measurement (Phase 0, not yet taken). One fewer connector
and no mode-switch cutout than the earlier mux-based design.

## Firmware-side prerequisites — DONE, builds clean, not yet hardware-tested

All implemented and verified to compile/link (RP2040 via cmake+ninja+arm-none-eabi-gcc, ESP32-S3
via `./build.sh -e fujiversal-intv`) as of 2026-08-09. None of this has run on real hardware yet.

- **RP2040** (`pico/intellivision/firmware/`): mailbox BOOTSEL doorbell
  (`FUJI_MB_BOOTSEL_DOORBELL` in `fuji_mailbox.h`, serviced in `fuji_mailbox_service()` via
  `reset_usb_boot()`); full removal of the MSC/flash_fs/fatfs stack and the local ROM
  browser/menu code (`IntyMenu`/`LoadGame`/`load_file`/`load_cfg`/etc). Measured result: SRAM
  free went from 15,532 B to **100,636 B** of 270,336 (build's `.bss`+`.data`+heap+stacks dropped
  from 254,804 to 169,700 bytes) — better than the ~81 KB estimate. `myboard.h`'s flash CLKDIV
  was deliberately left at 4 (zbit) since the bench cart still needs it; flip to 2 for this
  board's Winbond flash when it exists. `intv/fujitest.bas` mirrors the new mailbox CONST.
- **ESP32-S3** (main fujinet-firmware tree): `include/pinmap/fujiversal-intv.h` (reuses the
  Freenove SD/UART/LED pins verbatim, adds `PIN_RP2040_RUN`=GPIO4, `PIN_RP2040_BOOTSEL`=GPIO5 —
  picked, not yet schematic-verified) + `build-platforms/platformio-fujiversal-intv.ini` +
  `data/webui/config/fujiversal-intv.yaml`; `lib/hardware/PicobootClient.{h,cpp}` (a second
  `usb_host` client alongside `ACMChannel`, implementing real PICOBOOT wire protocol vendored
  from `boot/picoboot.h`/`picoboot_constants.h` — see `lib/hardware/picoboot_protocol/`, copied
  from `/usr/share/pico-sdk`, BSD-3-Clause); `ACMChannel::setExpectedDevice()` + a call site in
  `rs232.cpp` gated on `PINMAP_FUJIVERSAL_INTV` so only this board's build filters by VID/PID
  (generic rs232/drivewire boards are untouched). Full firmware build succeeded: RAM 19.9%
  (65,284/327,680 B), flash 28.6% (3,000,924/10,485,760 B).
- **Not implemented**: the two RP2040-control GPIOs' schematic wiring (transistors Q2/Q3 in the
  BOM) doesn't exist yet — the pinmap numbers are a placeholder pending Phase 1. `PicobootClient`
  is untested against a real RP2040-in-BOOTSEL; test it via hardware BOOTSEL forcing (ground/drive
  the two new S3 GPIOs by hand before Q2/Q3 exist) before trusting the flash logic, per the plan's
  verification step 4.

## What's left (needs KiCad/FreeCAD GUI + bench hardware — not done in this pass)

1. Measure console 5V headroom and cart-bay clearance (Phase 0) — physical hardware, user must do this.
2. Draw the four schematic sheets in the KiCad GUI against the pin maps and topology above.
3. 4-layer PCB layout, DRC/ERC clean, gerbers + BOM/CPL with real LCSC part numbers (draft BOM in
   `BOM-draft.csv`).
4. FreeCAD enclosure rework from `3DModel/PiRTOII/PiRTOII_Cart.FCStd`, tongue-only fit-check print
   before committing to full shells.
5. Hardware validation of everything in "Firmware-side prerequisites" above — none of it has
   touched real silicon yet.