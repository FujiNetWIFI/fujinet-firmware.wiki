# Table of Contents
* [FujiApple: the Apple II & III FujiNet](#fujiapple-the-apple-ii--iii-fujinet)
* [Getting to Know Your FujiNet](#Getting-to-Know-Your-FujiNet)
* [Supported Apple II & III Systems](#Supported-Apple-II--III-Systems)
* [Hooking Up FujiNet](#Hooking-Up-FujiNet)
* [Apple System Specifics](#Apple-System-Specifics)
* [Navigating CONFIG](#Navigating-CONFIG)
* [Web User Interface](#Web-User-Interface)
* [Updating Firmware](#Updating-Firmware)
* [Finding and Loading Software](#Finding-and-Loading-Software)
* [Apple Disk Types, Filesystems and Slots](#Apple-Disk-Types-Filesystems-and-Slots) – Oliver & wiese in Discord
* [Apple II Slots and FujiNet disk drive slots](#Apple-II-Slots-and-FujiNet-disk-drive-slots) – Oliver in Discord
* [Apple IIc ROM Versions](#Apple-IIc-ROM-Versions) – Find out what ROM you have in your IIc
* [ProDOS](#ProDOS) – So many versions, this is a list of all of them
* [DOS Breakdown](#DOS3-vs-ProDOS) - a technical exploration of the differences in DOS for Apple 2

# FujiApple: the Apple II & III FujiNet

The “production ready” version of the FujiApple, Rev1, was released in June 2023. A SmartPort enabled Apple II/III is required for most functions (see below for expansion card combinations providing SmartPort functionality for non-SmartPort-native Apples).

FujiNet emulates the following: SmartPort drives (HDV, PO, 2MG), Disk II (WOZ, PO [140k], DSK), CP/M, clock, modem, and printer. The clock, modem, and printer are presented as SmartPort devices, and therefore require software or ROM support (e.g. printer support is available via a custom Apple IIc ROM on that model).

CP/M support is via a fully emulated [RunCPM](https://github.com/MockbaTheBorg/RunCPM) environment with storage provided by the built-in microSD slot.

>**NOTE:** Rev0 and Rev00 do not support CP/M without a hardware modification to the board, but all other functions are supported. 

# Getting to Know Your FujiNet
* The FujiNet will obtain power from the SmartPort cable and power itself when the Apple is turned on. There is no power switch for your FujiNet.
* FujiNet has a push/push MicroSD slot. An SD card is not required for use. The SD card must be formatted FAT32. The exFAT format is not supported.
* There are 2 status LEDs: white is WiFi connection, amber/yellow is bus activity status (SmartPort/Disk II).
* There are 2 buttons: Button A (Function To Be Determined) and Reset
* There is one IDC20 port for SmartPort/Disk II connections with the suitable cable/adaptor based on interface/controller

# Supported Apple II & III Systems

### Natively
* Apple IIgs
* Apple IIc (SmartPort functionality not available on ROM 255)
* Apple IIc+

### With SmartPort Card
* Apple II+
* Apple IIe
* Apple IIe Enhanced/Platinum
* Most clones of the above machines
* Apple III & III+

### SmartPort Cards

#### Extensively Tested and working
* [KBOOHK softSP Card](https://ct6502.org/product/softsp) v6 (or newer) and I/O Controller/5.25 Drive Controller Card
* [A2Pico](https://jcm-1.com/product/a2pico/) with [softSP](https://github.com/oliverschmidt/softsp) v6 (or newer)
* Grappler+ w/ DIY softSP (E)EPROM v6 (or newer) and I/O Controller/5.25 Drive Controller Card
* SuperSerial w/ DIY softSP (E)EPROM v5 and I/O Controller/5.25 Drive Controller Card

#### Minimally tested and Issues
* Apple Liron: SmartPort mode only, no Disk II mode
* [Yellowstone](https://www.bigmessowires.com/yellowstone) (currently not working for Apple III)
  * Must be used with IDC20 cable only, no DB19 Adapter

### “Solo” 5.25" Disk Controller Cards (no softSP)
* Original Disk II Interface Card with two IDC20 headers (16 sector PROMs only)
* Apple I/O Controller/5.25 Drive Controller with DB19 connector

### Supported Drive Types by Interface Card/Computer

|Card/Computer|SmartPort|Disk II D1<sup>1</sup>|Disk II D2<sup>1</sup>|
|---|:---:|:---:|:---:|
|**Disk II Interface Card (IDC20)**|Y<sup>2</sup>|Y<sup>3</sup>|Y<sup>3</sup>|
|**I/O Controller/5.25 Drive Controller (DB19)**|Y<sup>2</sup>|Y|Y|
|**LIRON Card (DB19)**|Y|N|N|
|**Yellowstone (IDC20)<sup>4,5</sup>**|Y|Y|Y|
|**Apple IIc ROM 255 (DB19)**|N|N|Y<sup>6</sup>|
|**Apple IIc ROM 0, 3, 4 (DB19)**|Y|N|Y|
|**Apple IIc+ (DB19)**|Y|Y|Y|
|**Apple IIgs (DB19)**|Y|Y|Y|
|**Apple III/III+ (IDC26/DB25)<sup>7</sup>**|Y<sup>8</sup>|Y<sup>3</sup>|Y<sup>3</sup>|
1. Disk II emulation is currently Read Only (Aug 2024).
1. With SoftSP card or equivalents.
1. Only one Disk II can be emulated, depending on how FujiNet is connected – Drive 1 when connected to the Apple II Interface Card’s Drive 1 header or Apple III/III+’s internal drive header, or Drive 2 when connected to the Apple II Interface Card’s Drive 2 header or Apple III/III+’s external port. Load disk image into FujiNet’s Disk II Drive 1 slot, which is presented to the interface as the sole emulated Disk II. Apple III/III+ require 26 pin to 20 pin adaptor.
1. Must be used with IDC20 cable, not DB19 adaptor. Yellowstone acts in either SmartPort *or* Disk II mode, not both at the same time.
1. Not currently working for Apple III/III+.
1. When plugged into Apple IIc ROM 255’s external DB19 floppy port.
1. Requires [driver](https://github.com/FujiNetWIFI/fujinet-apps/tree/master/drivers/apple3). Internal port is IDC26, external port for Apple III is IDC26, and for Apple III+ is DB25.
1. With SoftSP card (or equivalent) via 26 pin to 20 pin adaptor cable or LIRON card, supports only the first two SmartPort block devices.

### Support Image Types by Drive Type

|Drive Type|DSK/DO|WOZ|PO|HDV|2MG|
|---|:---:|:---:|:---:|:---:|:---:|
|**SmartPort**|Y<sup>1</sup>|N|Y|Y|Y|
|**Disk II**|Y|Y<sup>2</sup>|Y<sup>2</sup>|N|N|

1. ProDOS images only.
1. 5¼" images only.

# Hooking Up FujiNet
For systems with native SmartPort or a DB19 Drive Controller card you will need a DB19 to IDC20 adapter that connects to the FujiNet.

For systems with an IDC20 header (two rows of ten pins), connect the FujiNet with an IDC20 cable. If using the Disk II card, be sure the cable is plugged in correctly to the Disk II or you could damage the FujiNet.

FujiNet Rev1 can emulate a second drive with the custom FujiNet DB19 adapter only when connected to the I/O Controller/5.25 Drive Controller cards. Older Rev0(00) prototypes and Rev1 without custom DB19 only support Disk II Drive 1.

>**NOTE:** The custom FujiNet DB19 adapter ***SHOULD NOT*** be used with other devices without confirming the pinout conforms to the other device pinout.

You can get adapters from the locations below:
* [FujiNet DB19 to IDC20 adapter](https://mozzwald.com/product-category/appleii/) or [build your own](https://github.com/FujiNetWIFI/fujinet-hardware/tree/master/AppleII)
* BMOW [DB-19 Male Adapter and Extension Cable](https://shop.bigmessowires.com/products/db-19-adapter-and-extension-cable)
* [A2Heaven Adapter](http://www.a2heaven.com/webshop/index.php?rt=product/product&product_id=125)

FujiNet is powered directly from the Apple II bus and no external power is required. You can, however, optionally power the FujiNet from the USB port onboard. The USB port is also used to [upgrade firmware](#Updating-Firmware) and provides debug output messages to a serial monitor on a computer. The web-based management and WebDAV access to the SD can continue to be accessed if powered from USB while the host Apple II is powered down.

# Apple System Specifics

## Apple II+/IIe

The first time you power on the Apple II FujiNet will have its CONFIG disk mounted. Press `[CTRL-RESET]` to get a prompt, then type `PR#X` (X=whichever slot your DIY SoftSP ROM card is in, e.g. `PR#5`), then press `[RETURN]` to load CONFIG. See [Navigating CONFIG](#Navigating-CONFIG) below.

## Apple IIc

Just plug in the FujiNet. Remove any floppies from the internal 5.25 drive. Power on the Apple. FujiNet will boot CONFIG.

>**NOTE:** it has been observed in testing on an Apple //c with the $FF (255) ROM, the Apple will not boot the FujiNet, resulting in only a failed floppy boot (both trying PR#6 or PR#7). This is a limitation of the Rom 255 Apple IIc as it did not have built-in support for SmartPort.

## Apple IIc+

Just plug in the FujiNet. Remove any floppies from the internal 3.5 drive. Power on the Apple. FujiNet will boot CONFIG.

## Apple IIgs

On Apple IIgs you can set boot device as Port 5 (SmartPort) by entering the Control Panel at boot (press `[Ctrl-Open Apple-Esc]`). Choose Disk and set startup disk to slot 5. Now your Apple IIgs won’t miss the FujiNet and ask you to attach a drive.

### Apple IIgs Keyboard tricks:
|Keys|Function|
|---|---|
|`Ctrl-Open Apple-Reset`|Reboot|
|`Ctrl-Shift-Open Apple-Reset`|Reboot and re-load BRAM (ROM 03)|
|`Ctrl-Open Apple-Option-Reset`|System test (`Open Apple-Option` to repeat)|
|`Option` while power-on|Menu to Reset standards|
|`Ctrl-Option-Reset`|Reboot and give menu|
|`Ctrl-Open Apple-Esc`|Go to Control Panel|
|`Ctrl-Open Apple-Shift-Esc`|More direct to Control Panel|
|`Shift` 5 times|Enable sticky keys (ROM 03 or Sys 6)|
|`Shift-Open Apple-Clear`|Enable keyboard mouse (ROM 03 or Sys 6)|
|`Ctrl-Open Apple-Del`|Clear keyboard type-ahead buffer|
|Hold `Open Apple`, then `Ctrl-Del`|Auto fire Button 0|
|`Shift-Period` on keypad|Comma|
|`Ctrl-Open Apple-2` in GS/OS desktop app|Select “About...”|
|`Ctrl-6`, then <key> in BASIC|Set cursor to <key>|
|`Ctrl-Open Apple-Option-N` at sliding Apple (i.e “Check Startup” screen)|Credits|

## Apple III & III+
Two options available to connect the FujiNet:
* Liron card – allows SmartPort drives only. This needs DB19 pin to 20 pin adapter to connect the FujiNet to the Liron card.
* SoftSP card or DIY SoftSP on Grappler+. FujiNet is connected to either the external or internal drive port with a 26pin to 20 adapter cable.

The Driver and some prebuilt 16MB SOS images are available here:
[Apple III FujiNet Driver](https://github.com/FujiNetWIFI/fujinet-apps/tree/master/drivers/apple3)

# Navigating CONFIG

![FujiApple-CONFIG-Main-Menu-scaled](https://github.com/FujiNetWIFI/fujinet-firmware/assets/1191098/89108f4f-a673-4cbc-9a47-fe976ae3a250)
The CONFIG screen for Apple II

The first time you boot FujiNet CONFIG it will prompt you to connect to WiFi. You can select your access point and enter its passphrase. This information is saved internally and if an SD card is present will be saved there also to [fnconfig.ini](https://github.com/FujiNetWIFI/fujinet-platformio/wiki/FujiNet-Configuration-File%3A-fnconfig.ini)

>**NOTE:** FujiNet is powered by the Espressif ESP32 chipset, which works on 2.4GHz WiFi networks **ONLY**. If you are using a “mixed” 2.4GHz/5GHz WiFi network (using both radio bands with the same SSID/network name), you ***MAY*** have problems connecting your FujiNet device to the network.

CONFIG was designed to be intuitive and reminiscent of Apple II programs like ProDOS. On the main CONFIG screen you will see host slots on top and disk slots on bottom. You can jump between the host slots and disk slots by pressing `[TAB]`. Pressing `[RETURN]` while a host slot is highlighted will begin the process of selecting and mounting a disk image from the host to an emulated disk drive.

Hosts can be:
* an IP address or hostname of a TNFS server (e.g. `apps.irata.online`, `fujinet.diller.org`, `tnfs.fujinet.online`, `10.0.27.222`)
* an SMB or FTP server URL in the form `SMB://server.address` or `FTP://server.address` – both require anonymous access, availability of which varies by server software, `server.address` can be an IP address or a domain name

Any host can also be named `SD` which points to the onboard SD card socket.

With a host entry selected, press `[E]` to edit it – host entries can be up to 30 characters long.

To boot from a SmartPort disk, select the desired host and subsequently a disk image file. It will prompt you to select a disk drive. The first four drives are SmartPort devices and the last two are Disk II Drive 1 and Drive 2. After selecting a drive you can choose to mount it Read Only (press `[R]` or `[RETURN]`) or Read/Write (press `[W]`).

>**NOTE 1:** most if not all public facing TNFS servers do not allow Write access so you should mount them Read Only.

>**NOTE 2:** Disk II emulation in FujiNet is Read Only (as of August 2024) so mount those disks as such.

When returned to the main CONFIG screen, press `[Esc]` to reset the Apple II. For those systems that need it, press `[CTRL-RESET]` and `PR#X` (X=whichever slot your DIY SoftSP ROM card is in, or the slot the physical drive interface card in in to boot from the Disk II emulated drive).

# Web User Interface
Your FujiNet makes available a simple web-based configuration interface when you visit your device’s IP address while it’s powered on.

For example, if your FujiNet’s IP address on your local network is “192.168.0.222”, you would visit `http://192.168.0.222/` in a browser connected to that same network.

To find the FujiNet's IP address, use the “Show Config” option (press `[C]`)when in the main screen of the CONFIG program.

You can also find the FujiNet in your router’s list of connected devices, or by its hostname (default: `FujiNet`, so you can usually navigate to `FujiNet.local`).

You can amend the FujiNet hostname if desired.

[[/images/fn_full-web-ui-1.png]]

>**NOTE:** not all components of the web UI work with Apple II at this point.

# Updating Firmware
You can download the FujiNet-Flasher (for Windows, macOS, or Linux), from [https://fujinet.online/download/](https://fujinet.online/download/). For more information, see [FujiNet-Flasher](https://github.com/FujiNetWIFI/fujinet-platformio/wiki/FujiNet-Flasher)

# Finding and Loading Software
There are some Apple II disk images available on various TNFS servers:
* tnfs.fujinet.online
* fujinet.diller.org
* apps.irata.online

The Host names can be entered in lower-case on the Apple II, however they will appear in UPPER CASE when the CONFIG app is reloaded. This is normal.

# Apple Disk Types, Filesystems and Slots 

* The below content from Discord has been editorialized to better fit the wiki.
* A discussion between Oliver and Wiese about properly mounting and using various Apple II disk images on FujiNet

**Oliver Schmidt:** 
Currently, The FN code base only thinks in terms of sector order. And then we try to decide what can be mounted where on the sector order. But that is totally wrong. You can mount both sector orders in both Disk II and SmartPort. The relevant point is the file system.

You [**wiese**] do a file system check in order to perform a sector order check. So far so good. But when I look at other targets then there are in example tapes that need to go into the virtual tape deck and disks that need to go into the virtual disk drive. So the purpose of the media type is to determine where it can be mounted.

And this goes currently conceptually wrong on the Apple II. For the question where a disk image can be mounted (Disk II or SmartPort) it’s not the sector order that is relevant. The sector order can always be fixed on the fly. For the question where a disk image can be mounted it’s the file system that is relevant. So the whole DSK DO PO thingy is wrong.

**wiese**: 
I was trying to make the minimal change for your bug report, but there were existing issues that I did not address. What would you suggest be done here?

**Oliver Schmidt**: 
The issue is that the current FN code is based on a misconception of Apple II disk images.

Right now there is:
* MEDIATYPE_DO
* MEDIATYPE_DSK
* MEDIATYPE_PO
* MEDIATYPE_WOZ

I think it should rather be:
* MEDIATYPE_WOZ
* MEDIATYPE_DO
* MEDIATYPE_DO_PF
* MEDIATYPE_PO
* MEDIATYPE_PO_PF
* MEDIATYPE_HDV

Description:
* MEDIATYPE_WOZ: Obvious
* MEDIATYPE_DO: .DSK or .DO 140kB file with (presumed) DOS 3.3 sector order and no ProDOS file system
* MEDIATYPE_DO_PF: .DSK or .DO 140kB file with (presumed) DOS 3.3 sector order and ProDOS file system
* MEDIATYPE_PO: .DSK or .PO 140kB file with (presumed) ProDOS sector order and no ProDOS file system
* MEDIATYPE_PO_PF: .DSK or .PO 140kB file with (presumed) ProDOS sector order and ProDOS file system
* MEDIATYPE_HDV: .PO or .HDV >140kB file with ProDOS sector order and ProDOS file system

Then you’d have these rules:
* MEDIATYPE_WOZ: Disk II
* MEDIATYPE_DO: Disk II
* MEDIATYPE_DO_PF: Disk II or SmartPort
* MEDIATYPE_PO: Disk II
* MEDIATYPE_PO_PF: Disk II or SmartPort
* MEDIATYPE_HDV: SmartPort


# Apple II Slots and FujiNet disk drive slots
_Author: Oliver Schmidt, from Discord conversation_

**Some more Apple II background:**
The original Apple II has 8 slots. Slot 0 is “somehow” limited and slot 7 is “somehow” extended. You already see “come from two sides” approach here. Slot 0 becomes quickly used for a certain thing, so there are slots 1-7 left. The first cards are parallel char I/O for printers and then serial char I/O for modems. The cards go naturally into slot 1 and 2.

When the Disk II is developed there’s again the idea to come from two sides. So when char I/O comes from the low slots, block I/O might come from the high slows. But slot 7 is still special so Disk II goes naturally in slot 6. Then comes the autostart ROM that can automatically find the Disk II and boot from it. Naturally that “find the Disk II” starts from slot 7 and goes downwards.

What would be if there were ever something one would want to rather boot from than the Disk II? Easy: Put that in slot 6 and move the Disk II to slot 5. But there wasn’t something like this coming quickly enough so there was software created that relied on Disk II being in slot 6. So it became a de-facto standard.

Then came SmartPort. The SmartPort card is always in a different slot than the Disk II card. You can’t combine both. It’s one of the most questionable decisions to put the SmartPort “card” in the //c into slot 5 instead of slot 7. Why? The SmartPort can quickly determine if there’s a drive connected at all that can be booted from. And if there isn’t it can have the autostart ROM try the next lower slot. On the other hand, the Disk II needs a very long time to determine that there’s no disk in the drive – and usually isn’t able to have the autostart ROM try the next lower slot.

Almost all of the time, the “extensions” of slot 7 aren’t relevant to the user. So today, it’s usual to put the SmartPort card into slot 7. This allows to quickly autoboot for the daily business while still allowing to specifically boot i.e. via PR#6 any software that relies on Disk II in slot 6.

**So what does that mean to FN?**

It doesn’t make sense to have the term “slot” presented to the user at any time:
The FN internal usage of “slot” confuses the user.
The Apple II usage of “slot” isn’t possible as FN can’t know nor presume any slot location of Disk II card and SmartPort card in the Apple II.

The only terminology that makes sense to the Apple II user is:

* Disk II
    * Drive 1
    * Drive 2
* SmartPort
    * Drive 1
    * Drive 2
    * Drive 3
    * Drive 4

**Some notes about Yellowstone Disk II and SmartPort modes**

In order to have ProDOS detect both SmartPort and Disk II, there need to be two firmwares in two Apple II expansion slots.

The Disk II plus SoftSP are two firmwares in two expansion slots (and the CFFA3000 is two firmwares in two expansion slots.) The Yellowstone is only one firmware in one expansion slot.

If you put the Yellowstone in SmartPort mode, it does all the Disk II handling on its own and makes the Disk II drives look like 140kB SmartPort devices to ProDOS. This may look like the same thing but it isn’t, i.e. ProDOS 2.5 comes with an improved Disk II handling but the Yellowstone doesn't know about it (at least not without a firmware update).

And if you want to switch between ProDOS and DOS3.3 you need to switch Yellowstone between SmartPort mode and Disk II mode.

## Some background on the number of SmartPort drives

Originally there was the Disk II interface. It has a ROM but that is only for booting. All software accesses the Disk II on hardware level. Moving from DOS 3.3 to ProDOS there was the ProDOS block driver interface introduced. That’s in contrast to the Disk II interface a (very simple) firmware interface so there are many totally different implementations possible and were actually done. i.e. the Slinky RAM card has such a ProDOS block driver interface, so ProDOS can use it as RAM disk without any driver software at all.

Later, the SmartPort was introduced. The SmartPort firmware interface was designed as an extension to the ProDOS block driver firmware interface. Every SmartPort firmware is expected to also support the ProDOS block driver interface.

Where are the benefits of the SmartPort interface over the ProDOS block driver interface?

1. 3 byte block numbers vs. 2 byte block numbers (8GB vs 32MB)
1. “many” drives vs. 2 drives

However, that doesn’t mean that ProDOS 8 is capable of leveraging all this. With ProDOS 8, the size limit is still 32MB and ProDOS 8 has a strict limit of 2 drives per slot. So in order to leverage the additional drives connected to a SmartPort interface, it needs to remap additional drives to phantom slots. Without going into details, this process is limited to one phantom slot, so as a result, ProDOS 8 supports 4 SmartPort drives. I personally know only little about GS/OS, but as far as I know GS/OS doesn’t have that limit. So for GS/OS it might make sense to support more SmartPort drives.

# Apple IIc ROM Versions	
https://www.apple2faq.com/apple2faq/apple-c-rom-versions/

Find out your ROM version by clicking Control-Reset typing right after boot and type print peek(64447)

## Original IIc ( $FBBF = $FF )

* Can use the IIc external drive only
* No AppleTalk firmware
* PR#7 boots the second drive
* Mouse firmware maps to slot 4
* Serial firmware does not mask incoming linefeed characters
* Serial firmware does not support XON/XOFF protocol

## 3.5 ROM IIc ( $FBBF = $00 )

* Can use the IIc external drive and the UniDisk 3.5 drive
* AppleTalk firmware maps to slot 7
* PR#7 returns the message “AppleTalk Off Line”
* Mouse firmware maps to slot 4
* Serial firmware defaults to mask all incoming linefeed characters
* Serial firmware supports XON/XOFF protocol

## Original “Memory-Expandable” IIc ( $FBBF = $03 )

* Can use the IIc external drive, the UniDisk 3.5 drive, and the IIc Memory Expansion Card
* Mouse firmware maps to slot 7
* No AppleTalk firmware
* PR#7 kills the system
* Serial firmware defaults to mask all incoming linefeed characters
* Serial firmware supports XON/XOFF protocol

## Revised “Memory-Expandable” IIc ( $FBBF = $04 )

* Same as Original “Memory-Expandable” IIc, plus:
* Keyboard buffering firmware bug fixed
* Firmware returns correct information when the Memory Expansion Card is not present

## Apple IIc Plus ( $FBBF = $05 )

* Can use the external IIc drive, the UniDisk 3.5 drive, the Apple 3.5 drives, but not the original IIc Memory Expansion Card.
* Contains a Memory Expansion Card connector
* 3.5" internal drive replaces 5.25" internal drive
* Mouse maps to slot 7
* PR#7 kills the system
* 4 MHz 65C02 microprocessor
* Accelerator chip and static RAM cache permit operation up to 4 MHz
* Keyboard replaced with Apple Standard Keyboard (minus numeric keypad)
* Internal power supply
* Internal modem connector
* Serial ports refitted with mini-DIN 8 connectors
* Headphone jack has been removed
* Volume control relocated above the keyboard
* 40/80 column switch replaced by keyboard (Sholes/Dvorak) switch


# ProDOS

The best ProDOS version to use is the latest (currently [August 2024] 2.4.3), available at:
https://prodos8.com/releases/

### Previous (Apple) ProDOS and BASIC.SYSTEM Versions
You can find these at: https://mirrors.apple2.org.za/Apple%20II%20Documentation%20Project/Software/Operating%20Systems/Apple%20ProDOS/Disk%20Images/

ProDOS:
|Version|Date|Size (Blocks)|Download|
|---|---|---|---|
|ProDOS 1.0|01-Aug-83|28|prodos-1.0-aug83.shk|
|ProDOS 1.0|01-Sep-83|30|prodos-1.0-sep83.shk|
|ProDOS 1.0|01-Oct-83|30|prodos-1.0-oct83.shk|
|ProDOS 1.0|01-Nov-83|28|prodos-1.0-nov83.shk|
|ProDOS 1.0.1|01-Jan-84|30|prodos-1.0.1.shk|
|ProDOS 1.0.2|15-Feb-84|30|prodos-1.0.2.shk|
|ProDOS 1.1|17-Aug-84|29|prodos-1.1.shk|
|ProDOS 1.1.1|18-Sep-84|29|prodos-1.1.1.shk|
|ProDOS-8 1.2 exp 04|07-Mar-86|30|prodos-1.2exp04.shk|
|ProDOS 8 v1.2|06-Sep-86|31|prodos-1.2.shk|
|ProDOS 8 v1.3|02-Dec-86|31|prodos-1.3.shk|
|ProDOS 8 v1.4 B|12-Feb-87|31|prodos-1.4_b.shk|
|ProDOS 8 v1.4B|12-Feb-87|31|prodos-1.4b.shk|
|ProDOS 8 v1.4|17-Apr-87|31|prodos-1.4.shk|
|ProDOS 8 v1.5|02-Apr-88|31|prodos-1.5.shk|
|ProDOS 8 v1.6|14-Jun-88|31|prodos-1.6.shk|
|ProDOS 8 v1.7B|08-Aug-88|31|prodos-1.7b.shk|
|ProDOS 8 v1.7|08-Aug-88|31|prodos-1.7.shk|
|ProDOS 8 v1.8|23-May-89|31|prodos-1.8.shk|
|ProDOS 8 v1.9|16-Jul-90|33|prodos-1.9.shk|
|ProDOS 8 v2.0|22-Jan-92|34|prodos-2.0.shk|
|ProDOS 8 v2.0.1|04-Mar-92|34|prodos-2.0.1.shk|
|ProDOS 8 v2.0.2|02-Nov-92|34|prodos-2.0.2.shk|
|ProDOS 8 v2.0.3|06-May-93|34|prodos-2.0.3.shk|

BASIC.SYSTEM:
|Version|Date|Download|
|---|---|---|
|ProDOS BASIC 1.0|01-Sep-83|basic.system-1.0-sep83.shk|
|ProDOS BASIC 1.0|15-Nov-83|basic.system-1.0-nov83.shk|
|ProDOS BASIC 1.1|18-Jun-84|basic.system-1.1.shk|
|ProDOS BASIC 1.2|14-Dec-87|basic.system-1.2.shk|
|ProDOS BASIC 1.3|17-Jun-89|basic.system-1.3.shk|
|ProDOS BASIC 1.4|01-Aug-89|basic.system-1.4.shk|
|ProDOS BASIC 1.4.1|17-Jul-90|basic.system-1.4.1.shk|
|ProDOS BASIC 1.5|06-May-93|basic.system-1.5.shk|


# DOS3 vs ProDOS 
A technical exploration

DOS 3.3 and ProDOS are two major disk operating systems for the Apple II series, and they differ significantly in how they handle data storage on floppy disks, particularly in the way they use disk sectors and blocks. Here's a technical comparison of the two:

### **DOS 3.3 Overview**
- **Year Released**: 1978
- **Disk Structure**: DOS 3.3 uses a **sector-based** system.
  - **Sectors**: The floppy disk is divided into **35 tracks**. Each track has **16 sectors**. Each sector is **256 bytes** in size. This gives a total capacity of about **143 KB** on a standard Apple II 5.25-inch floppy disk.
  - **Addressing**: DOS 3.3 uses a **track/sector** addressing system to locate data on the disk. To access a file, DOS 3.3 looks up the appropriate track and sector in a File Allocation Table (FAT)-like system.
  - **Disk Layout**:
    - Track 0 is usually reserved for the **catalog** (file directory) and DOS itself.
    - Other tracks hold file data.
    - Files can be fragmented across the disk by sectors.
  
  - **Sector Skew**: DOS 3.3 uses a sector skewing method, meaning the sectors on a track are written in a specific non-sequential order to account for the delay in the disk rotation speed. This reduces the time the read/write head must wait for the next sector to rotate under it, optimizing performance.

  - **Disk I/O**: The operating system reads and writes to specific sectors using machine code routines, which perform low-level manipulation of the floppy disk controller to issue read/write commands.

### **ProDOS Overview**
- **Year Released**: 1983
- **Disk Structure**: ProDOS introduced a **block-based** system, moving away from the sector-based system of DOS 3.3.
  - **Blocks**: ProDOS uses **512-byte blocks** instead of 256-byte sectors. The same 5.25-inch floppy disk that DOS 3.3 uses (with 143 KB capacity) now contains **280 blocks** of 512 bytes each. ProDOS blocks still consist of two 256-byte sectors, so each physical read/write operation at the block level is really two sector reads/writes. 
  - **Addressing**: ProDOS uses **block numbers** instead of track/sector pairs. This simplifies disk access because the system doesn’t need to keep track of two separate values (track and sector). Blocks are addressed in a linear fashion, and the ProDOS file system manages file data more efficiently.
  
  - **Disk Layout**:
    - **Block 0** and **Block 1** are reserved for the boot block (loader).
    - The directory and file information are stored in **special blocks** instead of being tied to specific tracks and sectors, allowing for a more flexible system.
  
  - **Optimized I/O**: ProDOS’s use of 512-byte blocks, larger than DOS 3.3’s 256-byte sectors, aligns with hardware that was more efficient at reading and writing larger chunks of data. This also reduces overhead when managing disk space and simplifies the low-level disk access code. 

  - **Sector Skew**: ProDOS uses a sector skewing method, since it still must read and write the sectors that make up the blocks.

**See more about sector skew below in the Follow Up Section.**

### **Low-Level Floppy Usage and Differences**

#### **File System Structure**:
- **DOS 3.3**: 
  - The catalog and directory structure are stored in sectors, with each entry pointing to specific tracks and sectors. As files grow, they can become fragmented across the disk, resulting in inefficiencies when the system reads from scattered sectors.
  - The file system is tightly bound to physical disk geometry (i.e., track and sector layout).

- **ProDOS**:
  - Files are stored in blocks, which are managed in a more abstract way compared to DOS 3.3. The directory structure is more advanced, supporting hierarchical file systems (folders and subdirectories), which DOS 3.3 lacks. ProDOS also supports larger storage devices, which is made possible by the block addressing system.
  - ProDOS can more efficiently manage disk space, and it’s better suited for higher-capacity media, like hard drives and RAM disks, as it isn't constrained by the limits of track/sector addressing.

#### **Disk Access Efficiency**:
- **DOS 3.3**:
  - Since it uses smaller 256-byte sectors, file access can involve more disk reads/writes, especially when files grow large. The disk drive’s head must move between different tracks and sectors, which can introduce delays due to the mechanical movement of the drive.
  - The use of sector skewing improves performance by reducing the waiting time for consecutive sectors, but it's still not as efficient as a block-based system.

- **ProDOS**:
  - The 512-byte block system reduces the number of I/O operations compared to DOS 3.3, especially for larger files. This results in better performance, especially when accessing larger files that span multiple blocks.
  - The block-based system also allows ProDOS to efficiently manage file fragmentation and reduce the amount of disk seeking needed for large files.

#### **Boot Process**:
- **DOS 3.3**: The first sector of track 0 contains the boot loader, which is responsible for loading DOS into memory. Once DOS is loaded, it takes control of the disk and file management system.
  
- **ProDOS**: The first two blocks (block 0 and block 1) contain the ProDOS boot code. When the system is booted, it reads these blocks, which contain a more sophisticated boot loader than DOS 3.3’s, partly because ProDOS is designed to support a wider range of devices (such as hard drives and larger storage systems).

### **Why the Transition to ProDOS?**
The transition to ProDOS from DOS 3.3 was driven by several factors:
- **Larger Storage Needs**: ProDOS was designed to support more than just 5.25-inch floppy disks. It could handle larger storage devices like 3.5-inch floppies, hard drives, and RAM disks, which DOS 3.3 struggled with.
- **Advanced File System**: ProDOS introduced a hierarchical file system, allowing for directories and subdirectories, which was critical as programs and data became more complex. DOS 3.3’s flat file system was too limiting for these needs.
- **Performance**: The 512-byte block system offered better performance for larger file operations and storage management.

### **Summary of Key Differences**:
| **Feature**             | **DOS 3.3**                             | **ProDOS**                               |
|-------------------------|-----------------------------------------|------------------------------------------|
| **Release Year**         | 1978                                    | 1983                                     |
| **Data Unit**            | Sector (256 bytes)                      | Block (512 bytes)                        |
| **Addressing**           | Track/Sector                            | Block Number                             |
| **Disk Capacity**        | 143 KB (35 tracks, 16 sectors/track)    | 143 KB (280 blocks)                      |
| **File System**          | Flat (no subdirectories)                | Hierarchical (supports directories)      |
| **Fragmentation**        | File fragmented across sectors          | Files managed in blocks, less fragmentation |
| **Boot Structure**       | Track 0, Sector 0 (boot sector)         | Block 0 and Block 1 (boot blocks)        |
| **Performance**          | Slower, uses sector skewing             | Faster, no sector skewing needed         |
| **Device Support**       | Only floppies                           | Supports hard drives, RAM disks, and floppies |

ProDOS was a significant step forward in terms of storage efficiency, system flexibility, and performance, marking a notable improvement over DOS 3.3 for Apple II systems.

## Follow Up To above

> For sector skewing - doesn't Prodos still use sectors under the blocks? And don't they have to skew since the floppy drives and circuts are all the same it can't magically make them faster? Can you examine that aspect more?

Yes, you're absolutely right! ProDOS *does* still rely on sectors at the hardware level, even though it operates with a higher-level abstraction of blocks. ProDOS blocks consist of two 256-byte sectors, so each physical read/write operation at the block level is really two sector reads/writes. The need for sector skewing remains because, as you mentioned, the hardware (the floppy drives and their circuits) hasn't changed. The rotational speed of the Apple II floppy drive is the same regardless of whether you're using DOS 3.3 or ProDOS, and thus the time it takes for the next sector to rotate under the read/write head must be accounted for.

Let's break this down and examine the implications more carefully:

### **Sector Skewing in DOS 3.3**
- **What is Sector Skewing?**: Floppy disks are spinning continuously, and once the read/write head reads a sector on the disk, the next sequential sector might have already spun past by the time the head is ready to read again. To prevent the system from having to wait for an entire disk rotation to catch the next sector, **sector skewing** ensures that sectors are written in a specific non-sequential order to reduce waiting time between reads.
  
  For example, DOS 3.3 doesn't store the sectors in purely sequential order on a track. Instead, if you want to read sector 1, the next physically adjacent sector might be sector 5 (depending on the skew factor), rather than sector 2.

- **How it Works in DOS 3.3**: The track layout of DOS 3.3 is skewed so that after reading one sector, the disk controller has just enough time to process the sector and be ready for the next one. This sector skew optimizes for the specific characteristics of the Apple II floppy drive's rotation speed.

### **Sector Skewing in ProDOS**
- **Block-Based System**: In ProDOS, even though it works at the level of 512-byte blocks, each block is still made up of two 256-byte sectors. So, when ProDOS reads a block, it’s really reading two sectors from the disk. Since ProDOS addresses the disk at the block level, these blocks are logically contiguous, but at the hardware level, you're still dealing with individual sectors. This means that **sector skewing is still necessary**, just as it was in DOS 3.3, because the drive mechanism has not changed.

- **Block Access**: While ProDOS abstracts storage into blocks, the physical floppy drive can’t bypass the need to read the two sectors sequentially from the disk. This means the system still has to consider how much time it will take for the next sector to come around under the read/write head after reading the first sector in the block. So, **ProDOS continues to skew sectors** within blocks to ensure the next sector in a block is available for reading by the time the drive has processed the first sector.

- **ProDOS’s Approach to Skewing**: The sector skew used by ProDOS differs from DOS 3.3, in part because ProDOS is designed with a more generalized disk access model. ProDOS aims for performance that works across multiple types of storage devices (like hard drives and RAM disks), whereas DOS 3.3 was designed specifically for 5.25-inch floppies. However, for 5.25-inch floppies, ProDOS maintains a sector skew to minimize rotational delay when reading the two sectors of a block.

### **Why Sector Skewing Still Matters in ProDOS**:
- **Floppy Drive Rotational Speed**: The floppy drives on Apple II machines spin at about 300 RPM (revolutions per minute), which translates to one revolution every 200 milliseconds. The Apple Disk II drive can read a 256-byte sector in about 15-20 milliseconds, so there’s always a need for sector skewing to ensure the next sector is available by the time the system is ready to read it.

- **Mechanical Constraints**: Because the Apple II floppy drives are mechanical devices, there's a delay in reading consecutive sectors. Even though ProDOS reads two sectors at a time (since each block is made up of two sectors), the mechanical nature of the drive means that if the sectors were written sequentially, it could lead to wasted time while waiting for the second sector in a block to rotate back around.

  By skewing the sectors within a block, ProDOS can minimize this rotational delay, ensuring that after reading one sector, the next sector is available to be read almost immediately.

### **Differences in Sector Skewing Between DOS 3.3 and ProDOS**:
- **DOS 3.3** uses a sector skew designed specifically to optimize the reading of individual sectors. Since files could be spread across different tracks and sectors, the system needed to optimize reading small chunks of data scattered across the disk.
  
- **ProDOS** optimizes at the block level, which means it skews sectors in a way that ensures efficient reading of **two sectors** at a time, minimizing delay between reading the two sectors that make up a block. While the exact skewing strategy differs from DOS 3.3, it still uses skewing to reduce waiting time between sector reads.

### **Key Takeaways**:
- **ProDOS does indeed still rely on sectors under the hood** when reading and writing to floppy disks. Blocks are made up of two 256-byte sectors, so the need for skewing hasn’t disappeared.
- **Sector skewing is still necessary** in ProDOS because the mechanical limitations of the Apple II floppy drives remain the same, regardless of whether DOS 3.3 or ProDOS is being used.
- The main difference between DOS 3.3 and ProDOS lies in how the skewing is implemented: DOS 3.3 optimizes for individual sector access, while ProDOS optimizes for block-based access.

This subtle but important detail helps ensure that ProDOS can deliver better performance by reducing unnecessary delays between sector reads, even though it operates at a higher level of abstraction (blocks).


