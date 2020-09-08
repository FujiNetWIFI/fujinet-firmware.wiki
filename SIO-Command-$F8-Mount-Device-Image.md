# Mount Device Image ($F8) 

## Description

Mount device image in slot specified by DAUX1. It as assumed the the host slot, mount (read or read/write), and file name has been previously set for the slot using command [$E2 Set Filename for Device Slot](SIO-Command-%24E2-Set-Filename-for-Device-Slot).

DAUX1 specifies the device slot to perform the operation on.

DAUX1 value `0x1A` selects the cassette tape slot.

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01 |
| DCOMND | $F8 |
| DSTATS | $80 |
| DBUF | $00 |
| DTIMLO | $0F | 
| DBYT | $00 |
| DAUX1 | Slot $00-$07 for disks, $1A for tape |
| DAUX2 | $00 |

## Examples

### C

    unsigned char image[256]="/path/to/disk.atr";
    
    // Mount Disk image
    OS.dcb.ddevic=0x70;
    OS.dcb.dunit=1;
    OS.dcb.dcomnd=0xF8;
    OS.dcb.dstats=0x80;
    OS.dcb.dbuf=&image;
    OS.dcb.dtimlo=0x0f;
    OS.dcb.dbyt=256;
    OS.dcb.daux=0; // Mount to D1:
    siov();
    
## See Also

* Unmount Device Image
