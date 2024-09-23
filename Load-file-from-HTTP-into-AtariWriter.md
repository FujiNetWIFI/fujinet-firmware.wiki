## For this test, you will need

* Atari
* FujiNet
* Working WiFi Connection
* atari-apps.irata.online in an available host slot.

The n-handler-dosxl.atr disk contains a copy of AtariWriter in file form, AW.COM.

## Steps

1. Power on FujiNet
1. Power on Atari
1. Wait for CONFIG to boot.
1. In Hosts, select atari-apps.irata.online host slot.
1. Select Tests/ directory
1. Select n-handler-dosxl.atr, select D1:, mount as R/O
1. Once HOSTS/DEVICES appears, press OPTION to boot. Keep holding OPTION to disable BASIC.
1. Wait for DOS XL banner.
1. Use NCD to set the directory to HTTP://FUJINET-TESTING.IRATA.ONLINE/
   ```
   D1:NCD N:HTTP://FUJINET-TESTING.IRATA.ONLINE/
   ```
1. Verify the directory with NPWD.
   ```
   D1:NPWD
   ```
1. Load AtariWriter.
   ```
   D1:AW
   ```
1. Once AtariWriter is started, press L to load file
1. at LOAD DEVICE:FILENAME prompt enter N:FMOUNT.DOC
1. File should load.
1. at SELECT LETTER prompt, press E to edit.
1. Verify that the FMOUNT document has loaded.
1. Power off Atari. Test done.

## Expected Result

* FMOUNT.DOC should load from the HTTP server, and should be editable.