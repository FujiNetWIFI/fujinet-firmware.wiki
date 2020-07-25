# Get Adapter Config ($E8) 

## Description

Return current network adapter configuration:

* SSID
* Local IP Address
* Gateway Address
* Netmask
* MAC Address

## Parameters

| DCB  	|Value 	|
|---	|---	|
| DDEVIC | $70 |
| DUNIT	| $01 |
| DCOMND | $E8 |
| DSTATS | $40 |
| DBUF | adapterConfig buffer (50 bytes) |
| DTIMLO | $0F | 
| DBYT | 50 |
| DAUX1 | 0 |
| DAUX2 | 0 |

## Examples

### C

    union
    {
      struct
      {
        char ssid[32];
        unsigned char localIP[4];
        unsigned char gateway[4];
        unsigned char netmask[4];
        unsigned char macAddress[6];
      };
      byte rawData[50];
    } adapterConfig;
       
    OS.dcb.ddevic=0x70;
    OS.dcb.dunit=1;
    OS.dcb.dcomnd=0xE8;
    OS.dcb.dstats=0x00;
    OS.dcb.dbuf=adapterConfig.rawData;
    OS.dcb.dtimlo=0x0f;
    OS.dcb.dbyt=44;
    OS.dcb.daux=0; 
    siov();
    
## See Also


## To be done

