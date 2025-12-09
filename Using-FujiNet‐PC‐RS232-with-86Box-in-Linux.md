If you want to use or develop FujiNet applications for MS-DOS, and you don't have a FujiNet (yet), you can connect a copy of [FujiNet-PC](https://github.com/FujiNetWIFI/fujinet-firmware/releases) to an emulator, such as [QEMU](https://qemu.org/) or [86Box](https://86box.net) via a pseudo-TTY (pty) in Linux. This should be adaptable to MacOS as well, using the appropriate device names. (can someone add them?)

_**Editor's Note**(If you're using Windows, We'd love adapting this example to use a virtual COM port such as [com0com](https://sourceforge.net/projects/com0com/)! Please add a page!)_

## How it's connected

```mermaid 
flowchart LR 
   A["FUJINET-RS232"] <--> B["/dev/pts/3"]
   B <--> C["86Box"]
```

To connect Fujinet-pc-rs232 to 86Box, a pseudo-tty (pty) is used. This is a type of virtual device that has some characteristics of a serial connection, as well as some characteristics of a TTY connection. When configured, 86Box will ask Linux to create the pty that fujinet-pc-rs232 can subsequently use.

## What is needed

* [86Box](https://86box.net/)
* A copy of the 86Box ROMs. (Where to get these is an exercise for the reader, there are many places.)
* An 86Box configuration file and folder containing your desired system configuration (an example is documented below)
* [FujiNet-PC-RS232](https://github.com/FujiNetWIFI/fujinet-firmware/releases); grab a nightly build.
* The Launcher Script (documented below)

## Example 86Box.cfg file

This file should be placed in a folder containing any of its dependencies, such as disk images. This example shows an IBM 5150 PC, with one serial port, and its passthrough attached to a virtual console. The passthrough was configured in this manner:

<img width="1119" height="433" alt="image" src="https://github.com/user-attachments/assets/3c996ace-0ba1-421b-913c-8d2f096aa9de" />

| Field                    | Value                          
|---                       |---
| Passthrough Mode         | Pseudo Terminal/Virtual Console
| Host Serial Device       | None
| Data Bits                | 8
| Stop Bits                | 1
| Baud Rate of Passthrough | 9600


## The Launcher Script

The Launcher script
