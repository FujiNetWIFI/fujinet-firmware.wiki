## For this test, you will need

* Atari Computer
* FujiNet
* Working Internet Connection
* Web Browser (Chrome currently broken!), on a PC or other suitable device.

## Steps

1. Power on FujiNet
1. Power on Atari
1. Boot into Config
1. Press C to show configuration
1. Make note of the hostname, you will connect to it in a web browser. Press a key to return to Hosts/drives.
1. If you do not have a host for atari-apps.irata.online, edit one of the host slots to add it to the list.
1. Select atari-apps.irata.online from hosts. Disk Images should appear.
1. Select Tests folder
1. Select printing-test.atr
1. Mount in D1:
1. Mount as R/O. Ensure that printing-test is mounted as R in D1:
1. Press OPTION to boot. hold OPTION to disable BASIC, if needed.
1. Wait for DOS XL.
1. Go to the hostname, in your web browser, e.g. http://espressif/ FujiNet Web Admin should appear.
1. Scroll to bottom of page. 
1. Select Atari 820 from Change Printer Type, which is a 40 column printer type. Press Change.
1. Verify printer type is now Atari 820 on P1:
1. At DOS XL command prompt, type the following:
   ```
   D1:COPY GPL40.TXT P:
   ```
1. Wait for operation to complete. (Approximately 4 minutes)
1. Go to web browser, click the printer icon below "Click to download your current print-out:"
1. Open the file.
1. Verify that a 40 column print-out of the GPL 3.0 occurred (Due to control character interpretation, last page will be weird. This is normal.)
1. Go to web browser, Change Printer type to 1027, which is an 80 column printer. Press Change
1. Verify that Current: is Atari 1027 on P1:
1. At DOS XL command prompt, type the following:
   ```
   D1:COPY GPL80.TXT P:
   ```
1. Wait for operation to complete. (Approximately 4 minutes)
1. Go to web browser, click printer icon below "Click to download your current print-out:"
1. Open the file.
1. Verify that an 80 column print-out of GPL 3.0 occurred.
1. Test done. Turn off Atari.

## Expected Result

* Two PDF files, containing 40 and 80 column printed output of the GNU Public License 3.0