# N: SIO Command Set Channel Mode ($FC)

This is a command for Devices $71-$78 - The N: Device (see [[SIO-Commands-for-Device-IDs-$71-to-$78]]).

## Description

Change the channel mode of the N: device.

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $71   	|
| DUNIT	| $01 - $04  	|
| DCOMND | $FC |
| DSTATS | $00 |
| DBUF | NULL |
| DTIMLO | $0F |
| DBYT | 0 |
| DAUX1 | Use the same value passed to [[N: SIO Command 'O' - Open]] |
| DAUX2 | The mode |

## Modes

* 0 - PROTOCOL
* 1 - JSON ([[Using the JSON Channel Mode]])

## Examples

### Atari BASIC

```basic
REM SET CHANNEL MODE JSON (CMD 252, AUX1=12, AUX2=1)
XIO 252,#1,12,1,"N:"
```

### C

```
/**
 * sio_channel_mode() - Change channel mode of opened stream
 */
void sio_channel_mode(unsigned char mode)
{
  OS.dcb.ddevic=0x71;
  OS.dcb.dunit=1;
  OS.dcb.dcomnd=0xFC;
  OS.dcb.dstats=0x00;
  OS.dcb.dbuf=NULL;
  OS.dcb.dtimlo=0x0f;
  OS.dcb.dbyt=0;
  OS.dcb.daux1=4; /* READ */
  OS.dcb.daux2=mode;
  siov();
}
```

## See Also

* [[N: SIO Command 'P' - Parse JSON]]
* [[N: SIO Command 'Q' - Query JSON]]
