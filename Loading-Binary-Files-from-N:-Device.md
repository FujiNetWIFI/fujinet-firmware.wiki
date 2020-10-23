## For this test, you will need

* Atari
* #FujiNet
* Working WiFi Connection
* atari-apps.irata.online in an available host slot.

## Steps

1. Power on #FujiNet
2. Power on Atari
3. Wait for CONFIG to boot.
4. In Hosts, select atari-apps.irata.online host slot.
5. Select Tests/ directory
6. Select n-handler-dosxl.atr, select D1:, mount as R/O
7. Once HOSTS/DEVICES appears, press OPTION to boot. Keep holding OPTION to disable BASIC.
8. Wait for DOS XL banner.
9. At DOS XL banner, change N:'s directory to http://fujinet-testing.irata.online/ by typing:
```
D1:NCD N:HTTP://FUJINET-TESTING.IRATA.ONLINE/
```
10. Verify that NCD has changed the directory by using NPWD:
```
D1:NPWD N:
HTTP://FUJINET-TESTING.IRATA.ONLINE/
```
11. Try loading Buried Bucks from this network location by typing:
```
D1:N:BURIEDBU
```
12. Wait for Buried Bucks to load.

## Expected Result

* Buried Bucks should load from the HTTP server and run.