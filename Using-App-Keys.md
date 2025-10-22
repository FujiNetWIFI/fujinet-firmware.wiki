# App Keys

App keys are small bits of data that an application can use to persist state on the FujiNet.

## Technical details

The [SIO command documentation](https://github.com/FujiNetWIFI/fujinet-firmware/wiki/SIO-Command-$DC-Open-App-Key) contains technical details of how to interact with the FujiNet to create and read App Keys.

## FujiNet Lib

`fujinet-lib` contains functions for using appkeys in C, see [header file here](https://github.com/FujiNetWIFI/fujinet-lib/blob/main/fujinet-fuji.h#L546).

An example is in the [fujinet-lib-examples repo](https://github.com/FujiNetWIFI/fujinet-lib-examples): [Example C code](https://github.com/FujiNetWIFI/fujinet-lib-examples/blob/main/fuji/appkey/src/main.c)