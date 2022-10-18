## Description

The Hash channel mode can be invoked using the [[N: SIO Command $FC - Set Channel Mode]] and setting the AUX2 value to '2', any writes to the channel will update the hash value, and any read will return the hash value in hexadecimal form, and clear it.

### A Note about AUX1

AUX1 should always have bits 2 and 3 (for READ and WRITE) set, so e.g. AUX1 = 12 is a safe bet. This will allow you to read and write from the I/O channel using CIO.

## Modes

Using [[N: SIO Command 'H' - Set Hash Type]] while in this mode, will clear the current hash, and use the hash type value specified in AUX2.

| AUX2 | Description
|--    |--
| 0    | MD5
| 1    | SHA1
| 2    | SHA256
| 3    | SHA224
| 4    | SHA384
| 5    | SHA512
| 6    | RIPEMD160
| 7    | MD4
| 8    | MD2

## Writing

Sending 'W'rite command to the network device, will cause the resulting data sent to be calculated into the hash.

## Reading

Reading will cause the resulting hash to be returned as a hexadecimal value, and the hash cleared.

## BASIC example

```
10 DIM A$(100)
20 OPEN #1,12,0,"N:NULL:///"
30 XIO 253,#1,12,2,"N:":REM HASH CHANNEL MODE
40 XIO ASC('H'),#1,12,1,"N:":REM USE SHA-1
50 PRINT #1;"THIS STRING WILL BE HASHED"
60 INPUT #1;A$
70 PRINT "SHA-1 HASH IS: ";A$
80 CLOSE #1
```
