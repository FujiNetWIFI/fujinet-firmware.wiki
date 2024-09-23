## For this test, you will need

* Atari
* FujiNet
* Working WiFi Connection
* atari-apps.irata.online in an available host slot.

## Steps

1. Power on FujiNet
1. Power on Atari
1. Wait for CONFIG to boot.
1. In Hosts, select atari-apps.irata.online host slot.
1. Select Tests/ directory
1. Select n-handler-dosxl.atr, select D1:, mount as R/O
1. Once HOSTS/DEVICES appears, press OPTION to boot. Keep holding OPTION to disable BASIC.
1. Wait for DOS XL banner.
1. At DOS XL banner, change N:'s directory to http://fujinet-testing.irata.online/ by typing:
   ```
   D1:NCD N:HTTP://FUJINET-TESTING.IRATA.ONLINE/
   ```
1. Verify that NCD has changed the directory by using NPWD:
   ```
   D1:NPWD N:
   HTTP://FUJINET-TESTING.IRATA.ONLINE/
   ```
1. Try loading Buried Bucks from this network location by typing:
   ```
   D1:N:BURIEDBU
   ```
1. Wait for Buried Bucks to load.

## Expected Result

* Buried Bucks should load from the HTTP server and run.