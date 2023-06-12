Commodore 64 Quickstart Guide
-----------------------------
Version and Date: June 2023
The information in this page is relevant for the time around June 2023.


# Hardware Options

FujiNet for Commodore is still under development and hardware is still in the experimental stage. FujiNet uses the IEC bus so building a prototype for testing is fairly simple, needing only 6 wires and an ESP32.

## Custom Prototype

You need an ESP32-WROVER Devkit board (minimum 8MB Flash, 8MB PSRAM), a DIN 6 plug and some wire to connect them. We recommend using the official ESP32-DEVKITC-VE made by Espressif. We have also had success with the Lolin D32 Pro which also has an onboard MicroSD card socket. Pinouts are defined in software and it is easiest to match the pinout of our [generic IEC board](https://github.com/FujiNetWIFI/fujinet-platformio/blob/master/include/pinmap/iec.h#L44).

## FujiApple

If you have a FujiApple Rev0 (FujiNet for Apple II) you can use it to test Commodore by building an adapter cable using the pinout below:

![IEC-to-FujiApple-Pinout](https://user-images.githubusercontent.com/1191098/233760453-512758d5-d633-4fe8-969e-e15951d4862b.png)


When configuring the firmware build, use `build_board = fujiapple-iec`.

# Firmware

You can follow the [Board Bring Up Guide](https://github.com/FujiNetWIFI/fujinet-platformio/wiki/Board-Bring-Up-Software) to install PlatformIO and build firmware for Commodore.

# Use FujiNet as a Modem
* startup C64 with Fujinet attached to IEC

```
LOAD"ML:NETCAT",8
RUN
```

In the NETCAT Type:
```
telnet://bbs.retroacademy.it:6510
```

Try out the Slideshows in PETSCI!


# Loading and running Apps

There are two network disk devices running in the CBM firmware: the standard (for FujiNet) TNFS device (given number 12 for CMB kernel) and the ML (Meatloaf) HTTP device 


### TNFS
Loading via TNFS should be familar if you have used FN on other supported platforms.

Note about CASE: In these and other examples you may see the LOAD command used with URIs that are upper or lower case. Due to the strangeness of PETSCII you should always be typing in UPPER CASE. When the URIs are sent out to the remote servers they will become lower case. So even if you see an example in lowercase here, type it on the Commodore in uppercase.

```
LOAD"TNFS://apps.irata.online/petsciiterm.prg",12
LOAD"TNFS://APPS.IRATA.ONLINE/COMMODORE/TESTS/ISS",12


RUN
```

Some more examples:
```
LOAD"TNFS://FUJINET.DILLER.ORG/C64/digdug.prg",12
LOAD"TNFS://FUJINET.DILLER.ORG/C64/digdug-6dh.prg",12
LOAD"TNFS://FUJINET.DILLER.ORG/C64/cds-test.prg",12

RUN
```


### MeatLoaf
Loading via meatloaf is done with the ML: prefix in the LOAD command. Some samples are below.
All the programs are 
```
LOAD"ML:GAME$",8

 LOAD"ML:EMPIRE",8,1

 LOAD"ML:DIGDUG",8,1
```

More information is available at https://meatloaf.cc


