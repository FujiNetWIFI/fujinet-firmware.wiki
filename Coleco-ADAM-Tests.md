## WiFi Network Test

1. Boot Config
2. Select IV (config)
3. Select SSID
4. Do you see the same # of networks that you have in the past? (I am definitely not)

## CP/M Disk Image Test

Slot 1: apps.irata.online /Coleco_Adam/CPM/CP-M 2.2 with FujiNet.dsk
Slot 2: Create new disk on SD, do not format with EOS

1. Mount as above
2. Boot
3. `FORMAT` drive `B`
4. Say yes when it asks you if you want to verify the format
5. `PIP B:=A:*.*[v]`

Repeat a few times.

To create a disk:
1. Go into `CONFIG`
2. Go into your SD card slot
3. Press `INSERT` to create a new disk image.
4. Place into slot 2.
5. Select 160K format.
6. DO NOT format with EOS header for this test.