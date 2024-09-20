## For this test, you will need

* Atari
* FujiNet
* WiFi Connection
* Atari-apps-irata.online added as a host slot.

## Steps

1. Power on FujiNet
1. Power on Atari
1. Boot to CONFIG
1. Ensure atari-apps.irata.online is in a host slot.
1. Select atari-apps.irata.online.
1. Select Comms folder
1. Select modem-programs.atr
1. Select D1:
1. Select R/O
1. Verify that modem-programs.atr is mounted as R on D1:
1. Press OPTION to boot.
1. Wait for Directory Menu
1. Select BTERM.COM to load BOBTerm
1. Wait for Bobterm to load.
1. Once BobTerm loads, and the menu is displayed, Find "Ascii" in the status bar.
1. Press **A** until Atari appears in place of Ascii. This ensures ATASCII translation is used.
1. Press **RETURN** to enter Terminal mode
1. Type AT **RETURN** (keypresses should echo)
1. FujiNet should respond **OK**
1. Type AT? **RETURN**
1. FujiNet should respond with help text.
1. Power off. Test done.

## Expected Result

* FujiNet should be able to effortlessly respond to commands in either ATASCII or ASCII modes.
