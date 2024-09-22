## What you need:

* Atari Computer (If you have an Atari 400 or 800, the BASIC cartridge as well.)
* FujiNet
* micro SD card in slot

_You must have completed the [[Testing Local SD Card Storage]] test._


## Steps:

_**If you have an Atari 400 or 800, insert the BASIC cartridge.**_

1. Power on Fujinet
1. Power on Atari
1. Wait until the **TNFS HOST LIST** and **DRIVE SLOTS** screen appears
1. Under **TNFS HOST LIST**, highlight **SD** and press _**RETURN**_
1. Highlight **Atari DOS** and press _**RETURN**_
1. Highlight **Atari DOS 2.0s.atr** and press _**RETURN**_
1. On the **MOUNT TO DRIVE SLOT** screen, highlight Slot/Drive 1 ("1   EMPTY") and press _**RETURN**_
1. The bottom of the screen shows "RETURN Read Only W Read/Write". Tap _**W**_
1. Back at the **DISK IMAGES** screen, tap _**N**_ to create a new disk
1. For the name, enter _**test.atr**_ and press _**RETURN**_
1. Note the **SIZE?** prompt at the bottom of the screen and tap _**1**_ for a 90K disk and press _**RETURN**_
1. At the **ARE YOU SURE (Y/N)** prompt, tap _**Y**_ (case insensitive) and press _**RETURN**_
1. At the **MOUNT TO DRIVE SLOT** screen, cursor down to slot 2 and press _**RETURN**_. Disk is mounted as Read/Write
1. On a 400/800 system, press _**OPTION**_ and let go. On an XL/XE series, press and hold _**OPTION**_ held.
1. On a 400/800 system, at the **READY** prompt, type _**DOS**_ and press _**RETURN**_. XL/XE will boot directly into DOS.
1. At **SELECT ITEM/DOS** menu, press _**I**_, followed by _**RETURN**_
1. At the **WHICH DRIVE TO FORMAT?** prompt, tap _**2**_ and press _**RETURN**_
1. At the **TYPE 'Y' TO FORMAT DISK 2** prompt, tap _**Y**_ and press _**RETURN**_
1. Back at the **SELECT ITEM/DOS** menu, tap _**A**_ and press _**RETURN**_
1. At the **DIRECTORY--** prompt, type _**D2:**_ and press _**RETURN**_
1. This gives you a directory on D2:. Confirm you see a **707 FREE SECTORS** message
1. Back at the **SELECT ITEM/DOS** menu, tap _**H**_ and press _**RETURN**_
1. At the **DRIVE TO WRITE DOS FILES TO** prompt, tap _**2**_ and press _**RETURN**_
1. At the **Type 'Y' to write DOS to DRIVE 2** prompt, tap _**Y**_ and press _**RETURN**_
1. Ensure you see no errors
1. Back at the **SELECT ITEM/DOS** menu, tap _**A**_ then press _**RETURN**_
1. At the **DIRECTORY--** prompt, type _**D2:**_ and press _**RETURN**_
1. Confirm you see the following: **DOS.SYS 039** (sectors), **DUP.SYS 042** (sectors), **626 FREE SECTORS**
1. On the FujiNet device, press the left-most (drive swap) button, confirmed by two blue LED flashes
1. Back at the **SELECT ITEM/DOS** menu, tap _**M**_ then press _**RETURN**_
1. At the **RUN FROM WHAT ADDRESS??** type _**E477**_ then press _**RETURN**_
1. This performs a cold start
1. Confirm that DOS boots. IF you see a **READY** prompt, type _**DOS**_ and press _**RETURN**_
1. You should now see a DOS menu on-screen

_Your test is complete. Power off the Atari. Power off the FujiNet._

## Expected Result:

* A New 90K disk called TEST.ATR which boots into DOS.

 