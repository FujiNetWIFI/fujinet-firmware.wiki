# Unmount Disk Image ($E9) 

## Description

Unmount Disk image in slot (1-8, corresponding to D1 to D8) specified by DAUX1. 

The ESP internally will issue a unmount command, and store the session ID to use internally when communicating with server, the implementer does not need to deal with this.

There is no explicit checking for whether a disk image is mounted in a given slot.

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01 |
| DCOMND | $E9 |
| DSTATS | $00 |
| DBUF | NULL |
| DTIMLO | $0F | 
| DBYT | 0 |
| DAUX1 | slot # (0-7) |
| DAUX2 | not used |

## Examples

### C
   
    // unMount Disk image
    OS.dcb.ddevic=0x70;
    OS.dcb.dunit=1;
    OS.dcb.dcomnd=0xE9;
    OS.dcb.dstats=0x00;
    OS.dcb.dbuf=NULL;
    OS.dcb.dtimlo=0x0f;
    OS.dcb.dbyt=0;
    OS.dcb.daux=0; // unmount D1:
    siov();
    
## See Also


## To be done

