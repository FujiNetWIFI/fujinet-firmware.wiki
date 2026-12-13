The FujiNet can turn any text, usually a URL, into a QR code and send it back in a form an
8-bit computer can draw: ATASCII or PETSCII characters, a 1-bit bitmap, packed bits, ANSI text
or SVG. The computer only has to put the bytes on screen. A phone can then scan the screen to
open a link, sign in somewhere, or download a file.

| Atari: ATASCII characters on the text screen | Apple II: the bitmap output in hi-res |
|---|---|
| <img width="336" height="224" alt="An 84-character URL as a 37×37 QR code in ATASCII on an Atari" src="https://github.com/user-attachments/assets/5f5401be-560c-4d37-970f-9ef8886d7c6d" /> | <img width="280" height="192" alt="The same URL as a hi-res bitmap on an Apple II" src="https://github.com/user-attachments/assets/e2f36521-08cb-40dd-922f-825d7a0f731b" /> |

Both encode the same 84-character URL, which needs a 37×37 code.

## Steps

| Step | fujinet-lib | Command |
|---|---|---|
| Send the text to encode (more than once to append) | `fuji_qrcode_input(data, len)` | `$BC` QRCODE_INPUT |
| Encode it | `fuji_qrcode_encode(version, ecc, shorten)` | `$BD` QRCODE_ENCODE |
| Choose an output format and get its length | `fuji_qrcode_length(mode, &len)` | `$BE` QRCODE_LENGTH |
| Read the output | `fuji_qrcode_output(buf, len)` | `$BF` QRCODE_OUTPUT |

## Using C with `fujinet-lib`
`qrcode_create()` does all four in one call:

```c
#include <fujinet-fuji.h>
#include <fujinet-qrcode.h>

static const char url[] = "https://fujinet.online/";
static uint8_t buf[1024];

int len = qrcode_create(0, QR_ECC_LOW, false, QR_OUTPUT_MODE_ATASCII,
                        (void *)url, strlen(url), buf, sizeof(buf));
if (len < 0) { /* error: -len is a fujinet-lib network error */ }
```

- `version` is the QR version, 1 to 40. Use 0 to let the FujiNet pick the smallest one that
  fits (see [Sizes](#sizes)).
- `ecc` is the error correction level: `QR_ECC_LOW`, `QR_ECC_MEDIUM`, `QR_ECC_QUARTILE` or
  `QR_ECC_HIGH`.
- `shorten` replaces a long URL with a short link to the FujiNet first (see
  [Shortening](#shortening)).
- Encoding fails if the text doesn't fit in the version and error correction you asked for.

The FujiNet keeps the encoded code until the next encode. Calling `fuji_qrcode_length()` again
with another mode re-renders it in that format, so one encode can be read as both ATASCII and a
bitmap. `fuji_qrcode_output()` can read the output in pieces: each read continues where the
last one stopped. Ask for every format you need before you read the last byte.

## Atari BASIC

The QR commands go to the FujiNet device itself (SIO device `$70`), not to `N:`, so BASIC
can't reach them with `XIO`. Instead it fills in the SIO device control block at `$0300`, then
calls SIOV through a 4-byte machine language routine (`PLA`, `JMP $E459`) placed at page 6.

| Step | DCOMND | DSTATS | Buffer | DBYT | DAUX1, DAUX2 |
|---|---|---|---|---|---|
| Input | `$BC` (188) | `$80` write | the text | its length | its length (low, high) |
| Encode | `$BD` (189) | `$00` none | | 0 | version, `shorten*16 + ecc` |
| Length | `$BE` (190) | `$40` read | 4 bytes | 4 | output mode, 0 |
| Output | `$BF` (191) | `$40` read | the output | its length | its length (low, high) |

```basic
10 REM QR CODE FROM THE FUJINET
20 DIM U$(120),B$(400),L$(4)
30 U$="https://fujinet.online/"
40 SH=0:REM 1 = SHORTEN THE URL
50 FOR I=0 TO 3:READ D:POKE 1536+I,D:NEXT I
60 DATA 104,76,89,228
100 REM INPUT: SEND THE TEXT
110 C=188:ST=128:A=ADR(U$):N=LEN(U$):A1=N:A2=0:GOSUB 1000
120 REM ENCODE: VERSION 0 = AUTO, ECC 0 = LOW
130 C=189:ST=0:A=0:N=0:A1=0:A2=SH*16+0:GOSUB 1000
140 REM LENGTH: MODE 4 = ATASCII
150 C=190:ST=64:A=ADR(L$):N=4:A1=4:A2=0:GOSUB 1000
160 L=PEEK(A)+256*PEEK(A+1)
170 REM OUTPUT: READ L BYTES INTO B$
180 B$(1)=" ":B$(L)=" ":B$(2)=B$
190 C=191:ST=64:A=ADR(B$):N=L:A1=L-INT(L/256)*256:A2=INT(L/256):GOSUB 1000
200 REM BYTE 1 IS THE SIZE IN MODULES
210 W=INT((PEEK(A)+1)/2)
220 POKE 709,0:POKE 710,14:POKE 712,14:POKE 752,1
230 POKE 82,INT((40-W)/2):PRINT CHR$(125)
240 PRINT B$(2,L);
250 GOTO 250
1000 REM SIO CALL TO THE FUJINET ($70)
1010 POKE 768,112:POKE 769,1:POKE 770,C:POKE 771,ST
1020 H=INT(A/256):POKE 772,A-H*256:POKE 773,H
1030 POKE 774,15:H=INT(N/256):POKE 776,N-H*256:POKE 777,H
1040 POKE 778,A1:POKE 779,A2
1050 X=USR(1536)
1060 IF PEEK(771)<>1 THEN PRINT "ERROR ";PEEK(771);" ON COMMAND ";C:END
1070 RETURN
```

- Type the URL with caps lock off. In lowercase it counts as 23 bytes and makes a 25×25 code.
  `HTTPS://FUJINET.ONLINE/` packs more tightly and fits in 21×21, but only a URL with no path
  (or a path that ignores case) still works in uppercase.
- Line 180 sets `B$` to length `L` before SIO fills it, so line 240 can print it as a string.
- Line 230 sets the left margin (`LMARGN`, location 82) to center the code. The ATASCII rows end
  in EOL, so each one starts at that margin.
- After the call, SIO leaves its status in DSTATS (771): 1 is success.
- The output needs one byte per 2×2 modules, plus one per row, plus one: `B$(400)` holds up to
  a 37×37 code (381 bytes).

## Sizes

A QR code is a square grid of *modules*, its black and white dots. Its *version* sets the size:
version 1 is 21×21 modules, and each version adds 4 more, up to version 40 at 177×177. A
version can hold more or less depending on the error correction level, which lets a scanner
read a code that is up to about 7% (L), 15% (M), 25% (Q) or 30% (H) damaged or obscured.

Approximate capacity in characters. URLs normally count as *bytes*. Text that is all digits, or
all uppercase letters, digits and ` $%*+-./:`, is packed more tightly.

| Version | Modules | Bytes (L) | Bytes (M) | Uppercase (L) | Digits (L) |
|---:|---:|---:|---:|---:|---:|
| 1 | 21×21 | 17 | 14 | 25 | 41 |
| 2 | 25×25 | 32 | 26 | 47 | 77 |
| 3 | 29×29 | 53 | 42 | 77 | 127 |
| 4 | 33×33 | 78 | 62 | 114 | 187 |
| 5 | 37×37 | 106 | 84 | 154 | 255 |
| 6 | 41×41 | 134 | 106 | 195 | 322 |
| 7 | 45×45 | 154 | 122 | 224 | 370 |
| 10 | 57×57 | 271 | 213 | 395 | 652 |
| 40 | 177×177 | 2953 | 2331 | 4296 | 7089 |

With version 0, the FujiNet picks the smallest version that holds the text at the error
correction level you asked for. If that version has room to spare, it raises the level to the
highest that still fits, so the code gets sturdier at no cost in size.

Smaller is better on an 8-bit screen. Phones need each module to be a few pixels wide, and the
code needs a light border (the *quiet zone*) about 4 modules wide. For example, 2×2 modules per
character on a 40×24 Atari text screen fits up to version 7 (23×23 characters). That holds a
URL of about 150 characters, but an 80-character URL already needs version 5.

## Output formats

| Mode | Name | Bytes | Layout |
|---:|---|---|---|
| 0 | `QR_OUTPUT_MODE_BINARY` | 1 + size²÷8 | Byte 0 is the size in modules. Then one bit per module, row after row with no padding, least significant bit first. 1 is dark. |
| 1 | `QR_OUTPUT_MODE_ANSI` | | Text for an ANSI terminal: two spaces per module, dark modules with a white background (`ESC[47m`), a newline after each row. No size byte. |
| 2 | `QR_OUTPUT_MODE_BITMAP` | 1 + size × ⌈size÷8⌉ | Byte 0 is the size. Then each row padded to whole bytes, most significant bit = leftmost module, 1 is dark. Ready to copy into 1-bit graphics memory. |
| 3 | `QR_OUTPUT_MODE_SVG` | | An SVG image, 5 pixels per module, with a 4-module white border. No size byte. |
| 4 | `QR_OUTPUT_MODE_ATASCII` | 1 + ⌈size÷2⌉ × (⌈size÷2⌉ + 1) | Byte 0 is the size. Then rows of ATASCII graphics characters, each one a 2×2 block of modules, and an EOL (155) after each row. |
| 5 | `QR_OUTPUT_MODE_PETSCII` | | PETSCII graphics characters, 2×2 modules each. Starts with a RETURN (13), each row starts with a space and ends with a RETURN, with RVS ON/OFF (18/146) codes as needed. No size byte. |

A version 1 code (21×21) is 57 bytes as binary, 64 as a bitmap and 133 as ATASCII.

- ATASCII has no character for the two diagonal 2×2 patterns, so the FujiNet uses the
  diagonal line characters (6 and 7) for them. Scanners still read the result (the Atari
  screenshots on this page decode), but for an exact code redefine those two characters in a
  custom font.
- In ANSI mode dark modules are drawn light, which on a dark terminal gives a light-on-dark
  code. Many phone scanners read these, but not all.
- Draw dark modules on a light background. On an Atari, set the text luminance to 0 and the
  background and border to white: `POKE 709,0:POKE 710,14:POKE 712,14`.

## Shortening

A long URL makes a big code. With `shorten` set, the FujiNet first swaps the URL for a short
link to its own web server, and encodes that instead:

```
https://github.com/FujiNetWIFI/fujinet-firmware/blob/master/lib/qrcode/qrmanager.cpp
   becomes
http://fujinet.local/url/0
```

The FujiNet remembers the original URL under that number. When a phone opens the short link,
the FujiNet's web server answers with a redirect (`303 See Other`) to the original URL. A short
link is 21 to 29 characters, depending on the IP address, so the code stays at version 2
(25×25) however long the URL is.

Here is the same 84-character URL as at the top of the page, shortened. It's 25×25 instead of
37×37, so each module gets more pixels.

| Atari | Apple II |
|---|---|
| <img width="336" height="224" alt="The URL shortened, as a 25×25 code on an Atari" src="https://github.com/user-attachments/assets/7eca1922-0d80-4fdc-bffa-9c4cbd6df54d" /> | <img width="280" height="192" alt="The URL shortened, as a 25×25 code on an Apple II" src="https://github.com/user-attachments/assets/9ef2a7df-5f5c-40b6-8a27-92ed072e9969" /> |

Short links have limits, because they point to the FujiNet, not to the internet:

- The phone must be on the same network as the FujiNet. Scanning from mobile data, or from
  anywhere else, won't work.
- The FujiNet keeps short links in memory. They stop working when it restarts, so don't print
  a shortened code or save it for later.
- The short link is plain `http://`. The URL it redirects to can be `https://`.
- FujiNet-PC makes short links with its hostname and port 8000: `http://hostname:8000/url/0`.

Turn shortening on to show a long link to someone sitting at the computer. Leave it off for a
code that has to work anywhere or later.

## Platform notes

- **Atari**: `fuji_qrcode_encode()` packs `shorten` and `ecc` into one byte (AUX2 =
  `shorten << 4 | ecc`). Use the fujinet-lib macro and it's done for you.
- **Atari text screen**: the ATASCII rows end in EOL and contain no other control codes, so the
  output can go straight to the screen editor. The screenshots write it to screen memory
  instead, after converting ATASCII to screen codes, so the code is centered.
- **Apple II**: the screenshots draw the bitmap output on hi-res page 1 in mixed mode, as
  4×4 pixels per module for the 37×37 code and 6×6 for the 25×25 one, with the caption in the
  text lines. The program is linked at `$4000` so it stays clear of hi-res page 1.

## Checking for firmware support

The commands on this page need a recent nightly build. Release 1.6.1 and earlier have QR
commands only on the Atari and the Apple II, and an older version of them that ignores
`shorten` and gets most output formats wrong. Other platforms get an error on older firmware.

A failed call alone won't catch the old Atari and Apple II version, so encode a known string and
check the result. `FUJINET` makes a version 1 code (21×21), which is 64 bytes as a bitmap:

```c
#include <stdbool.h>
#include <fujinet-fuji.h>
#include <fujinet-qrcode.h>

static char probe[] = "FUJINET";

bool qrcode_supported(void)
{
    unsigned long len = 0;

    if (!fuji_qrcode_input(probe, 7))
        return false;
    if (!fuji_qrcode_encode(1, QR_ECC_LOW, false))
        return false;
    if (!fuji_qrcode_length(QR_OUTPUT_MODE_BITMAP, &len))
        return false;
    return len == 64;   /* 1 size byte + 21 rows of 3 bytes */
}
```

Run the check once at startup. Your next encode replaces the code it leaves behind.
