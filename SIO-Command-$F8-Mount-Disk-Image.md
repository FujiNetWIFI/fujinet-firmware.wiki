# Mount Disk Image ($F8) 

## Description

Mount Disk image in slot (1-8, corresponding to D1 to D8) specified by DAUX1. Buffer is 256 bytes, containing NUL terminated full path to filename.

The ESP internally will issue a mount command, and store the session ID to use internally when communicating with server, the implementer does not need to deal with this.

There is no explicit checking for whether a disk image is mounted in a given slot.

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01 |
| DCOMND | $F8 |
| DSTATS | $80 |
| DBUF | Pointer to 256 byte buffer containing full path to ATR image |
| DTIMLO | $0F | 
| DBYT | 256 |
| DAUX1 | slot # (0-7) |
| DAUX2 | option bits (0=READ, 1=READ/WRITE, 7=FETCH WHOLE DISK IMAGE |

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

* Eject Disk Image
* Query Disk Image in Slot

## To be done

* Addition of image mounting mode (R/O, R/W, Cache disk to flash, etc.)

