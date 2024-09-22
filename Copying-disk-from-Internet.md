## For this test, you will need

* Atari Computer
* FujiNet
* micro SD card slot inserted
* completed the [[Creating New Disk]] test

## Steps

1. Power on FujiNet
1. Power on Atari
1. Wait for CONFIG
1. Verify that Atari DOS is in D1: and Test is in D2:
1. Press D for device slots, the first device slot should be selected.
1. press E to eject the first device slot. It should now read Empty.
1. Press down arrow to select second device slot.
1. Press E to eject the second device slot. It should now read empty.
1. Press H to switch back to Host Slots
1. Select SD
1. Select SCOPY810.ATR from the SD slot.
1. Mount in Device 1
1. Mount read only. Verify that SCOPY810.ATR is in D1: and mounted R
1. Press down arrow to select second host slot.
1. Press E to edit
1. Change to fujinet.online and press **RETURN**
1. Press **RETURN** once more to select it.
1. Select Games
1. Select Jumpman.atr
1. Mount in D2:
1. Mount R/O. Verify that Jumpman is in D2: and mounted R
1. Select SD, once more.
1. Select test.atr we previously created
1. Mount in Device 3
1. Mount R/O. Verify that test.atr is in D3: and mounted W
1. Press and HOLD OPTION to boot. (BASIC must be disabled for SCOPY810 to work)
1. Ensure Sector Copier 810 boots.
1. Set Source drive to 2.
1. Set Destination Drive to 3.
1. Set beginning sector to 1, end sector to 2D0
1. YES for all YES/NO options.
1. Press START to do sector copy
1. Wait for copy to complete. No errors should occur.
1. Once completed, press DISK SWAP button, to rotate all disks. Wait for momentary blue blash. The copied Jumpman should now be in D1:
1. Turn off Atari.
1. Turn on Atari while holding down OPTION, to disable BASIC (if needed).
1. Wait for Jumpman to boot from the now copied disk on the SD card.

## Expected Result

* Jumpman should be copied from the Internet located disk image, onto a disk image located on the SD card slot.
* The resulting image should boot and work just like the Jumpman that was booted from [[Boot a Game from Fujinet.Online]]

# Revisions

* Adjusted test instructions to account for SCOPY810 needing BASIC disabled, as well as starting sector number. thanks to Herb Schaltegger (2020-07-28)