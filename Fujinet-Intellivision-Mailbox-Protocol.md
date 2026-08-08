# Intellivision FujiNet Mailbox Protocol

This page documents the memory-mapped mailbox that lets Intellivision programs talk to
FujiNet through the PiRTO II-based RP2040 cartridge. It's implemented in
[`pico/intellivision/`](../tree/master/pico/intellivision), and exercised end-to-end by
the `fujitest` IntyBASIC demo in `pico/intellivision/intv/fujitest.bas`.

## Architecture

```
Intellivision --CP-1610 bus--> RP2040 (PiRTO II fork) --USB CDC--> ESP32-S3 fujiversal-rs232
   IntyBASIC        PEEK/POKE $9800-$9FFF mailbox         device->host      FujiBus/SLIP
```

- The Intellivision side only ever does `PEEK`/`POKE` into a RAM window at
  `$9800`-`$9FFF`. There is no bus master/slave dance on the Intellivision side at all —
  it's just shared memory.
- The RP2040 (`pico/intellivision/firmware/inty_cart.c`, `fuji_mailbox_service()`) polls
  that RAM window every frame. When it sees a new request, it translates it into a
  FujiBus/SLIP packet (`fujibus.c`, a plain-C port of
  `lib/bus/rs232/FujiBusPacket.cpp`), sends it to the ESP32-S3 over USB CDC, waits for the
  reply, and writes the reply back into the mailbox.
- The ESP32-S3 runs a normal `fujiversal-rs232` build of fujinet-firmware. As far as it's
  concerned, it's just talking RS232/FujiBus to a host — it has no idea an Intellivision is
  on the other end of that USB cable.

Because the wire protocol between the RP2040 and the ESP32-S3 is byte-for-byte the same
FujiBus/SLIP framing used elsewhere in fujinet-firmware, every device and command ID in
this doc (`0x70` = Fuji, `0x71` = network device N1, `FUJICMD_*`, `NETCMD_*`, ...) is the
same one used by every other FujiNet-attached platform. This page only documents the
mailbox shim that gets an Intellivision program's request onto that bus.

## The mailbox

`$9800`-`$9FFF` (2048 bytes) is a plain RAM window — no bank switching, no I/O
side-effects, just `PEEK`/`POKE`. The RP2040 side treats it as `RAM[]` starting at index
`FUJI_MB_BASE = 0x1800` (`RAM[]` is indexed by `addr - 0x8000`). The layout below is the
single source of truth in `pico/intellivision/firmware/fuji_mailbox.h`; IntyBASIC has no
`#include`, so `intv/fujitest.bas` hardcodes the same offsets by hand as `CONST`s — if this
layout ever changes, both files need updating together.

| Offset (from `$9800`) | Intellivision addr | Name | Direction | Meaning |
|---|---|---|---|---|
| `$00` | `$9800` | `MAGIC0` | RP2040 → Inty | `'F'` (0x46) once the mailbox is alive |
| `$01` | `$9801` | `MAGIC1` | RP2040 → Inty | `'N'` (0x4E) once the mailbox is alive |
| `$02` | `$9802` | `PROTO_VER` | RP2040 → Inty | Currently `1` |
| `$03` | `$9803` | `SEQ` | Inty → RP2040 | Bump (wrapping, skip `0`) to start a transaction |
| `$04` | `$9804` | `ACKSEQ` | RP2040 → Inty | Set `== SEQ` once the reply is ready |
| `$05` | `$9805` | `DEVICE` | Inty → RP2040 | FujiBus device id, e.g. `$70`, `$71` |
| `$06` | `$9806` | `CMD` | Inty → RP2040 | FujiBus command id |
| `$07` | `$9807` | `NPARAM` | Inty → RP2040 | Param count, 0-8 |
| `$08`-`$09` | `$9808`-`$9809` | `TXLEN_LO`/`HI` | Inty → RP2040 | Request payload length, little-endian |
| `$0A` | `$980A` | `STATUS` | RP2040 → Inty | Diagnostic only — see below, poll `ACKSEQ`, not this |
| `$0B` | `$980B` | `ERR` | RP2040 → Inty | `fb_status_t` of the last transaction (link/timeout/framing errors) |
| `$0C`-`$0D` | `$980C`-`$980D` | `RXLEN_LO`/`HI` | RP2040 → Inty | Reply payload length, little-endian |
| `$0E` | `$980E` | `REPLY_CMD` | RP2040 → Inty | `FUJICMD_ACK` (`$06`) or `FUJICMD_NAK` (`$15`) |
| `$0F` | `$980F` | `LINK` | RP2040 → Inty | `1` if the ESP32-S3 is enumerated over USB |
| `$10`-`$1F` | `$9810`-`$981F` | `PARAM_SIZE[0..7]` | Inty → RP2040 | One byte per param: size in bytes (`1`, `2`, or `4`) |
| `$20`-`$3F` | `$9820`-`$983F` | `PARAM_VAL[0..7]` | Inty → RP2040 | 8 slots × 4 bytes each, little-endian |
| `$40`-`$13F` | `$9840`-`$993F` | `TX` | Inty → RP2040 | Request payload, up to 256 bytes |
| `$140`-`$73F` | `$9940`-`$9F3F` | `RX` | RP2040 → Inty | Reply payload, up to 1536 bytes |

`STATUS` values: `IDLE=0`, `BUSY=1`, `OK=2`, `ERR=3`. It's written for debugging visibility
only — the real interlock is `SEQ`/`ACKSEQ`, described next.

## Handshake

The mailbox is driven by a sequence-number interlock, not a status flag or a request/ack
GPIO line:

1. Wait for `MAGIC0`/`MAGIC1` to read `'F'`/`'N'` — the RP2040 mailbox is up. (This can lag
   a fresh Intellivision boot, since the RP2040 boots and initializes the window itself;
   `fujitest.bas` polls for up to 180 frames / 3s.)
2. Fill in `DEVICE`, `CMD`, `NPARAM`, `PARAM_SIZE[]`/`PARAM_VAL[]` for however many params
   you're sending, `TXLEN_LO`/`HI`, and the `TX` payload bytes — **in that order, `SEQ`
   last**.
3. Poke `SEQ` to `peek(ACKSEQ) + 1` (wrapping, skipping `0`). This must be derived from the
   RP2040's own persisted `ACKSEQ`, not a local counter — see the callout below.
4. Poll `ACKSEQ` until it equals the `SEQ` you just sent (bounded — `fujitest.bas` allows
   900 frames / 15s, since the RP2040 itself may wait up to 3s for the USB link to come up
   plus up to 5s for the ESP32-S3 to reply).
5. Once `ACKSEQ == SEQ`, the reply is ready: check `REPLY_CMD` (`FUJICMD_ACK` vs
   `FUJICMD_NAK`), read `RXLEN_LO`/`HI`, and read `RXLEN` bytes out of `RX`. If `ERR` is
   nonzero the RP2040 never got a usable reply from the ESP32-S3 at all (no USB link,
   timeout, or bad SLIP frame) — `REPLY_CMD`/`RX` are stale/zeroed in that case.

The RP2040 services **at most one transaction per `SEQ` bump**. Re-poking `SEQ` with the
value it's already sitting at is a no-op — a timed-out Inty retry can never cause the
RP2040 to replay a stale command, but it also means a genuinely new request always needs a
genuinely new `SEQ` value.

> **Why `SEQ` must come from `ACKSEQ`, not a local variable.** A console reset re-zeroes
> every IntyBASIC variable, but it does **not** reset the RP2040 — `ACKSEQ` survives across
> Intellivision resets. If you compute `SEQ` from a local counter starting at 0, every reset
> recomputes the exact same first value (`0 + 1 = 1`), which already matches whatever
> `ACKSEQ` was left at from the previous run. The RP2040 sees `SEQ == ACKSEQ` and does
> nothing — no request is ever sent again after the very first boot. Always compute
> `seq = peek(FN_ACKSEQ) + 1` (and skip `0` on wraparound, since `0` would look pre-acked).

## Params vs. payload

Two different ways to pass data to the RP2040, matching the underlying FujiBus wire format
exactly:

- **Params** (`NPARAM`, `PARAM_SIZE[]`, `PARAM_VAL[]`): small fixed-width values — access
  modes, lengths, offsets, status request types. Up to 8 of them, each 1/2/4 bytes,
  little-endian.
- **Payload** (`TXLEN_LO`/`HI` + `TX`): variable-length byte data — a URL to open, bytes to
  write to a socket. Up to 256 bytes on the way in (`FUJI_MB_TX_MAX`), up to 1536 bytes on
  the way back (`FUJI_MB_RX_MAX`).

Which commands need payload vs. just params is defined by each device's command handler on
the ESP32-S3 side (e.g. `lib/device/rs232/network.cpp`), not by the mailbox itself — the
mailbox is a generic transport.

## Example 1: `GET_ADAPTERCONFIG_EXTENDED` (device `$70`, the Fuji device)

This is what `fujitest.bas` actually sends. No params, no payload — the whole request is
just device + command:

```basic
CONST FN_SEQ=$9803
CONST FN_ACKSEQ=$9804
CONST FN_DEVICE=$9805
CONST FN_CMD=$9806
CONST FN_NPARAM=$9807
CONST FN_TXLEN_LO=$9808
CONST FN_TXLEN_HI=$9809
CONST FN_REPLY_CMD=$980E
CONST FN_ERR=$980B
CONST FN_RX=$9940

CONST FUJI_DEVICEID_FUJINET=$70
CONST FUJICMD_GET_ADAPTERCONFIG_EXTENDED=$C4
CONST FUJICMD_ACK=$06

poke (FN_DEVICE),FUJI_DEVICEID_FUJINET
poke (FN_CMD),FUJICMD_GET_ADAPTERCONFIG_EXTENDED
poke (FN_NPARAM),0
poke (FN_TXLEN_LO),0
poke (FN_TXLEN_HI),0

seq=peek(FN_ACKSEQ)+1
if seq=0 then seq=1
poke (FN_SEQ),seq

#t=0
while (peek(FN_ACKSEQ)<>seq) and (#t<900)
    #t=#t+1
    wait
wend
if #t>=900 then
    print at 60,"TIMEOUT - NO FUJINET"
    goto halt
end if

if peek(FN_REPLY_CMD)<>FUJICMD_ACK then
    print at 60,"FUJINET ERROR "
    print at 74,<1>peek(FN_ERR)
    goto halt
end if

' Reply is a 240-byte AdapterConfigExtended struct at FN_RX. E.g. SSID
' starts at offset 0, firmware version at offset 125, local IP at offset
' 140 -- see lib/device/fujiDevice.h in the main tree for the full layout.
```

See `pico/intellivision/intv/fujitest.bas` for the full program, including the bounded
"mailbox not up" wait and the routines that print SSID/version/IP to the screen.

## Example 2: opening, reading/writing, and closing a network socket (device `$71`)

`$71` is FujiNet network device N1 (`$71`-`$78` are N1-N8, per-slot). The command IDs below
are the same `NETCMD_*` values defined in `include/fujiCommandID.h` and used by every other
FujiNet bus backend — the RS232/FujiBus handler for them lives in
`lib/device/rs232/network.cpp`.

| Command | `CMD` value | Params | Payload |
|---|---|---|---|
| Open | `NETCMD_OPEN` = `$4F` | `param0` = access mode, `param1` = translation mode | TX = URL string |
| Write | `NETCMD_WRITE` = `$57` | `param0` = byte count | TX = bytes to write |
| Read | `NETCMD_READ` = `$52` | `param0` = byte count to read | none (bytes come back in RX) |
| Status | `NETCMD_STATUS` = `$53` | `param1` = status request type (0 = default) | none |
| Close | `NETCMD_CLOSE` = `$43` | none | none |

Access modes (`fileAccessMode_t`, `lib/network-protocol/Protocol.h`): `READ=4`,
`WRITE=8`, `READWRITE=12`. Translation modes (`netProtoTranslation_t`, same file):
`NONE=0`, `CR=1`, `LF=2`, `CRLF=3`, `PETSCII=4`.

The default `NETCMD_STATUS` reply is 4 bytes: `[bytes_waiting_lo, bytes_waiting_hi,
connected, error]` (`connected` is 0/1, `error` is an `NDEV_STATUS` code — `1` is success).

### Open a TCP connection, write a line, read the response, close

```basic
    CONST FN_SEQ=$9803
    CONST FN_ACKSEQ=$9804
    CONST FN_DEVICE=$9805
    CONST FN_CMD=$9806
    CONST FN_NPARAM=$9807
    CONST FN_TXLEN_LO=$9808
    CONST FN_TXLEN_HI=$9809
    CONST FN_REPLY_CMD=$980E
    CONST FN_ERR=$980B
    CONST FN_RXLEN_LO=$980C
    CONST FN_RXLEN_HI=$980D
    CONST FN_RX=$9940
    CONST FN_TX=$9840
    CONST FN_PARAM_SIZE=$9810
    CONST FN_PARAM_VAL=$9820

    CONST FUJI_DEVICEID_N1=$71
    CONST NETCMD_OPEN=$4F
    CONST NETCMD_WRITE=$57
    CONST NETCMD_READ=$52
    CONST NETCMD_CLOSE=$43
    CONST FUJICMD_ACK=$06

    CONST ACCESS_READWRITE=12
    CONST TRANS_NONE=0

' -- helper: bump SEQ and wait for ACKSEQ (see gosub below) --

' 1) OPEN tcp://host:port, read+write mode, no translation
    poke (FN_DEVICE),FUJI_DEVICEID_N1
    poke (FN_CMD),NETCMD_OPEN
    poke (FN_NPARAM),2
    poke (FN_PARAM_SIZE+0),1 : poke (FN_PARAM_VAL+0),ACCESS_READWRITE
    poke (FN_PARAM_SIZE+1),1 : poke (FN_PARAM_VAL+4),TRANS_NONE

    url$="N:TCP://EXAMPLE.COM:23" ' or "tcp://..." -- devicespec convention, not case sensitive
    for i=0 to len(url$)-1
        poke (FN_TX+i),asc(mid$(url$,i,1))
    next i
    poke (FN_TXLEN_LO),len(url$) : poke (FN_TXLEN_HI),0

    gosub fn_transact
    if peek(FN_REPLY_CMD)<>FUJICMD_ACK then
        print at 40,"OPEN FAILED ERR="
        print at 56,<1>peek(FN_ERR)
        goto halt
    end if

' 2) WRITE 5 bytes ("HELLO") to the open socket
    poke (FN_DEVICE),FUJI_DEVICEID_N1
    poke (FN_CMD),NETCMD_WRITE
    poke (FN_NPARAM),1
    poke (FN_PARAM_SIZE+0),2 : poke (FN_PARAM_VAL+0),5

    msg$="HELLO"
    for i=0 to 4
        poke (FN_TX+i),asc(mid$(msg$,i,1))
    next i
    poke (FN_TXLEN_LO),5 : poke (FN_TXLEN_HI),0

    gosub fn_transact
    if peek(FN_REPLY_CMD)<>FUJICMD_ACK then
        print at 40,"WRITE FAILED"
        goto halt
    end if

' 3) READ up to 32 bytes back
    poke (FN_DEVICE),FUJI_DEVICEID_N1
    poke (FN_CMD),NETCMD_READ
    poke (FN_NPARAM),1
    poke (FN_PARAM_SIZE+0),2 : poke (FN_PARAM_VAL+0),32
    poke (FN_TXLEN_LO),0 : poke (FN_TXLEN_HI),0

    gosub fn_transact
    if peek(FN_REPLY_CMD)=FUJICMD_ACK then
        rxlen=peek(FN_RXLEN_LO)+peek(FN_RXLEN_HI)*256
        for i=0 to rxlen-1
            c=peek(FN_RX+i) and 255
            if c<32 or c>126 then c=32
            print at 60+i,(c-32)*8+7
        next i
    end if

' 4) CLOSE
    poke (FN_DEVICE),FUJI_DEVICEID_N1
    poke (FN_CMD),NETCMD_CLOSE
    poke (FN_NPARAM),0
    poke (FN_TXLEN_LO),0 : poke (FN_TXLEN_HI),0
    gosub fn_transact

halt:
    wait
    goto halt

' Bumps SEQ from the RP2040's own persisted ACKSEQ and waits (bounded) for
' the reply -- see the "why SEQ must come from ACKSEQ" callout above.
fn_transact: procedure
    seq=peek(FN_ACKSEQ)+1
    if seq=0 then seq=1
    poke (FN_SEQ),seq
    #t=0
    while (peek(FN_ACKSEQ)<>seq) and (#t<900)
        #t=#t+1
        wait
    wend
end
```

A few things worth calling out if you adapt this:

- The `PARAM_VAL` slots are 4 bytes wide *per param* regardless of the param's declared
  `size` (`FN_PARAM_VAL + i*4`), even though only the low `size` bytes are actually read.
  The example above only pokes the low byte(s) since both params here are 1-byte values.
- `param1` for `OPEN` lives in slot index 1, i.e. `FN_PARAM_VAL+4` (slot 1's base), not
  `FN_PARAM_VAL+1`.
- `NETCMD_READ`'s count is read back from `RXLEN_LO`/`HI`, which may be *less* than what you
  asked for — always loop on the returned length, not the requested one.
- Every step above must go through the same `SEQ`/`ACKSEQ` handshake as a fresh
  transaction — there's no "stay open, stream" mode at the mailbox level; each open/write/
  read/close is its own request/reply round trip.

## See also

- `pico/intellivision/firmware/fuji_mailbox.h` — canonical mailbox layout.
- `pico/intellivision/firmware/fujibus.c`/`.h` — the SLIP/FujiBus codec running on the
  RP2040, ported line-for-line from `lib/bus/rs232/FujiBusPacket.cpp`.
- `pico/intellivision/intv/fujitest.bas` — the full working IntyBASIC demo.
- `include/fujiCommandID.h` — every `FUJICMD_*`/`NETCMD_*`/`DISKCMD_*` id in the codebase.
- `lib/device/rs232/network.cpp` — the network device command handlers referenced above.
- `pico/intellivision/README.md` — build instructions and jzIntv smoke-testing notes.