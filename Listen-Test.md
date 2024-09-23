## For this test, you will need

* Atari
* FujiNet
* Working WiFi Connection
* A computer that can initiate a TELNET connection (referred to Host 2)
* Atari-apps.irata.online in an available host slot.

## Steps

1. Power on FujiNet
1. Power on Atari
1. Wait for CONFIG to boot.
1. Press C to get configuration. Make note of hostname.
1. Ensure Atari-apps.irata.online is in an available host slot.
1. Select Atari-apps.irata.online
1. Select Comms folder
1. Select modem-programs.atr
1. Select D1:
1. Select R/O
1. Verify that modem-programs.atr is mounted as R in D1:
1. Press **OPTION** to boot.
1. Wait for Disk Directory
1. Select BTERM.COM
1. Wait for BOBTerm to load
1. Once BOBTerm is loaded, press **RETURN** to enter Terminal Mode.
1. Type AT **RETURN** to verify that FujiNet is working properly.
1. FujiNet should reply "OK"
1. TYPE ATPORT2000 **RETURN** to tell FujiNet to listen for connections on TCP port 2000.
1. FujiNet should reply "OK"
1. On Host 2, initiate a TELNET connection to the noted hostname.
1. FujiNet should respond with repeated RING, every second.
1. On Atari, type ATA **RETURN** to accept the connection.
1. FujiNet should respond with CONNECT 2400
1. Type Hello World. **RETURN** on Atari. Keypresses will not echo.
1. Verify that Hello World. is visible on Host B telnet.
1. Type Hello Back. on Host B. Keypresses will echo on Host B, but will not be sent until **ENTER** is pressed.
1. Ensure Hello Back. printed on Atari.
1. Close TELNET connection from Host B.
1. Verify that NO CARRIER is shown from FujiNet.
1. Verify that FujiNet is back in command mode by typing AT **RETURN**
1. FujiNet should echo back, "OK"
1. Test Done. Power off.

## Expected Result

* Another computer is able to connect to listening FujiNet on specified TCP port and communicate.