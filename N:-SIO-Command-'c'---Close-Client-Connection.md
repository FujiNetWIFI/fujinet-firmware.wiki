# N: SIO Command Close Client Connection ($63) ['c'] 

This is a command for Devices $71-$78 - The N: Device (see [[SIO-Commands-for-Device-IDs-$71-to-$78]]).

## Description

Causes the connection accepted by 'A' to be closed, without closing the parent (server) listening socket, allowing for another connection to be accepted.

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $71   	|
| DUNIT	| $01 - $04  	|
| DCOMND | $63 'c' |
| DSTATS | $00 |
| DBUF | NULL |
| DTIMLO | $0F |
| DBYT | 0 |
| DAUX1 | 0 |
| DAUX2 | 0 |

## Examples

### Atari BASIC

```basic
REM Close Client Connection (CMD 99 'c')
XIO 99,#1,0,0,"N:"
```

### CC65

```
  OS.dcb.ddevic=0x71;
  OS.dcb.dunit=1;
  OS.dcb.dcomnd='c';
  OS.dcb.dstats=0x00;
  OS.dcb.dbuf=NULL;
  OS.dcb.dtimlo=0x0f;
  OS.dcb.dbyt=0;
  OS.dcb.daux=0;
  siov();
```

## See Also

Put other related command links here.

