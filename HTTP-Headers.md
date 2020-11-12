Causes the input and output channels of a network device to accept READs for header responses, and WRITEs to request specific headers to the server before the response is sent.

This means, that WRITEs for requested headers must occur before any response body reads, and any READs for headers collected by [[HTTP Collect Headers]] MUST be done after the response has been sent by the server.

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $71   	|
| DUNIT	| $01 - $04  	|
| DCOMND | $48 'H' |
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
  OS.dcb.dcomnd='H';
  OS.dcb.dstats=0x00;
  OS.dcb.dbuf=NULL;
  OS.dcb.dtimlo=0x0f;
  OS.dcb.dbyt=0;
  OS.dcb.daux=1; // enable
  siov();
```

## See Also

Put other related command links here.

