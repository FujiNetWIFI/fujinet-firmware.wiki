This is a command for Device $70 - The FujiNet Device itself (see [[SIO-Commands-for-Device-ID-$70]]).

# Unmount Host ($E6)

## Description

Unmount the host slot specified by DAUX1. This terminates any open session with the TNFS server in the specified host slot.

## Parameters

| DCB    |Value |
|---     |---   |
| DDEVIC | $70  |
| DUNIT	 | $01 	|
| DCOMND | $E6  |
| DSTATS | $00  |
| DBUF   | 0    |
| DTIMLO | 15   | 
| DBYT   | 0    |
| DAUX1  | low byte of new position  | 
| DAUX2  | Not used                  |

## Examples


## See Also

* Mount Host
