## Description

When an N: device is opened with the HTTP protocol, with AUX1=13, this causes any data previously written via [[N: SIO Command 'W' - Write]] to be sent via HTTP POST. The channel mode will then be set to allow the response to be read via [[N: SIO Command 'R' - Read]]. 

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $71   	|
| DUNIT	| $01 - $04  	|
| DCOMND | $50 'P' |
| DSTATS | $00 |
| DBUF | NULL |
| DTIMLO | $0F |
| DBYT | 0 |
| DAUX1 | 0 |
| DAUX2 | 1=enable, 0=disable |

## Examples

### CC65

```
  OS.dcb.ddevic=0x71;
  OS.dcb.dunit=1;
  OS.dcb.dcomnd='P';
  OS.dcb.dstats=0x00;
  OS.dcb.dbuf=NULL;
  OS.dcb.dtimlo=0x0f;
  OS.dcb.dbyt=0;
  OS.dcb.daux=0;
  siov();
```

## See Also

Put other related command links here.

