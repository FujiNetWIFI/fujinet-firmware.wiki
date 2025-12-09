If you want to use or develop FujiNet applications for MS-DOS, and you don't have a FujiNet (yet), you can connect a copy of [FujiNet-PC](https://github.com/FujiNetWIFI/fujinet-firmware/releases) to an emulator, such as [QEMU](https://qemu.org/) or [86Box](https://86box.net) via a pseudo-TTY (pty) in Linux. This should be adaptable to MacOS as well, using the appropriate device names. (can someone add them?)

_**Editor's Note**(If you're using Windows, We'd love adapting this example to use a virtual COM port such as [com0com](https://sourceforge.net/projects/com0com/)! Please add a page!)_

## How it's connected

```mermaid 
flowchart LR 
    A[86Box] <--> B[/dev/pts/3] 
    B <--> C[fujinet-pc-rs232] 
```

To connect Fujinet-pc-rs232 to 86Box, a pseudo-tty (pty) is used. This is a type of virtual device that has some characteristics of a serial connection, as well as some characteristics of a TTY connection. When configured, 86Box will ask Linux to create the pty that fujinet-pc-rs232 can subsequently use.

