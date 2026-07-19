This is a command for Device $70 - The FujiNet Device itself (see [[SIO-Commands-for-Device-ID-$70]]).

# Open App Key ($DC)

## Description

This command is required prior to performing a [Write App Key](SIO-Command-$DE-Write-App-Key) or [Read App Key](SIO-Command-$DD-Read-App-Key) command, as it sets the details needed for the key.

A six-byte buffer is sent from the Atari to FujiNet with the following information:

| Size | Value | Notes |
| ---  | ---   | ---   |
| 2 bytes | creator ID | see below |
| 1 byte | app ID | Creator-specified value (0-255) |
| 1 byte | key ID | Creator-specified value (0-255) |
| 1 byte | open mode | 0 = read, 1 = write |
| 1 byte | reserved | 0 - currently unused |

App keys are stored as files in the `/FujiNet` directory on the SD card. **Note that only SD storage is currently supported for app key storage, and app key reads/writes will fail if no SD card is installed.**  The file name is constructed using the hexadecimal values for creator, app, and key.  e.g. `/FujiNet/B0C1010A.key`

There's currently no need to close an app key, as it is immediately closed after an App Key Read or Write operation. The close function may be used in the future.

### Creator IDs

This is an unsigned 16-bit value, which should allow for more than enough creators. Values from 0-255 (0x00-0xFF) are reserved for internal use by FujiNet - please don't use any value in this range.

Although there's currently no official registry for FujiNet Creator ID's, we will document them here as we're informed they're in use.

#### Known Creator IDs and AppIDs

| Creator ID | Creator | AppID | App |
| - | - | - | - |
| 0x0001 | FujiNet | 0x01  | Lobby Client |
| 0x0001 | FujiNet | 0x02  | FujiNet Config |
| 0x0909 | @tschak909 | 0x01 | Reversi |
| 0x0909 | @tschak909 | 0x02 | Tile Tool |
| 0x2222 | @shawnjefferson | 0x01 | Z-Machine Client |
| 0x3022 | @mozzwald | 0x01 | AI SAM |
| 0x3022 | @mozzwald | 0x02 | FujiRealm |
| 0x4E42 | @nwah |||
| 0x5364 | @radioation |||
| 0x6502 | COMPUTE's Gazette | 0x01 | Gorillas |
| 0xB0C1 | @bocianu |0x01  | Weather |
| 0xB0C1 | @bocianu |0x02  | News |
| 0xB177 | @billkendrick |0x01 | [APOD](http://newbreedsoftware.com/fujinet-apod/) |
| 0xB177 | @billkendrick |0x02 | [ISS Tracker](http://newbreedsoftware.com/fujinet-iss-tracker/) |
| 0xB177 | @billkendrick |0x03 | [Firefighter](http://www.newbreedsoftware.com/firefighter/) |
| 0xBEE5 | @benjamink|0x01 | FujiBlogger |
| 0xBEEF | @frachel (Schadret) |||
| 0xD00D | @Brad | 0x01 | YAIL (Yet Another Image Loader) |
| 0xDE17 | @delysio |||
| 0xDEC0 | @demicode |||
| 0xE41C | @ericcarrgh |||
| 0xFE0C | @fe(nr)oc(k) | 0x01 | config-ng |
| 0xFE0C | @fe(nr)oc(k) | 0x02 | bouncy-world-client |
| 0xFEED | @TechCowboy |||
| 0xB00B | @NZSPY |0x01 | [Fuji-Llama](https://github.com/NZSPY/Fuji-Rama) |
| 0x0901 | @richstephens |0x01|FujiNet Stocks|
| 0x0901 | @richstephens |0x02|CoCo3 vt100|
| 0x5552 | @slaapliedje |0x01|Ur|
| 0xBEBE | @massive |0x01|Texas Hold 'Em|

* Note: Creator ID range `0x0000`-`0x00FF` is **Reserved** for FujiNet use

### Lobby Client App Key IDs
While the Lobby Client owns 0x0001:0x01, each participating Game Client may reserve a Key ID under that space. When a server is chosen in the Lobby, it will write out the server endpoint to that app key, which the Game Client may read to know where to connect.

Key ID `0` is reserved for the player's name, and is meant to be used across all game clients.

| Creator ID | Creator | AppID | Key (appkey) | Registered Use
| - | - | - | - | - |
| 0x0001 | FujiNet | 0x01  | 0x0 | Player Name (shared) |
| 0x0001 | FujiNet | 0x01  | 0x01 | 5 Card Stud / Poker |
| 0x0001 | FujiNet | 0x01  | 0x02 | Reversi |
| 0x0001 | FujiNet | 0x01  | 0x03 | Fujitzee |
| 0x0001 | FujiNet | 0x01  | 0x04 | Fuji-Rama |
| 0x0001 | FujiNet | 0x01  | 0x05 | Battleship |
| 0x0001 | FujiNet | 0x01  | 0x06 | Ur|
| 0x0001 | FujiNet | 0x01  | 0x07 | Gorillas |
| 0x0001 | FujiNet | 0x01  | 0x08 | Texas Hold'em |


## Parameters

| DCB    |Value |
|---     |---   |
| DDEVIC | $70  |
| DUNIT	 | $01 	|
| DCOMND | $DC  |
| DSTATS | $80  |
| DBUF   | Pointer 6-byte buffer with structure specified above |
| DTIMLO | 15   | 
| DBYT   | 6 |
| DAUX  | Not used |


## Examples

* [fujinet-lib examples for appkeys](https://github.com/FujiNetWIFI/fujinet-lib-examples/blob/main/fuji/appkey/src/main.c)
* [appkey-sample in the fujinet-apps](https://github.com/FujiNetWIFI/fujinet-apps/tree/master/appkey-sample) repository.

## See Also

* [Read App Key](SIO-Command-$DD-Read-App-Key)
* [Write App Key](SIO-Command-$DE-Write-App-Key)
