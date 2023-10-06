## For this test, you will need

* Atari Computer
* FujiNet
* Working WiFi Connection
* A host slot set to atari-apps.irata.online

## Steps

1. Power on #FujiNet
1. Power on Atari
1. Wait for CONFIG to boot.
1. Select atari-apps.irata.online
1. Select Atari_8-bit folder.
1. Select Comms folder.
1. Select modem-programs.atr
1. Ensure that modem-programs.atr is mounted as R on D1:
1. Press OPTION to boot.
1. Wait for menu.
1. Select 1 for Bobterm from the menu. Wait for BOBTerm to load.
1. Once BOBTerm is loaded, Press B to select 2400 baud. 
1. Press B again to select 4800 baud.
1. Press RETURN to enter Terminal Mode.
1. Type AT **RETURN** (keypresses should echo)
1. #FujiNet should respond OK
1. Type ATDT southernamis.ddns.net **RETURN**
1. Fujinet will attempt to connect to Southern Amis BBS. 
1. Modem should respond with CONNECT 4800, followed by BBS login.
1. If the BBS is busy, then try the Basement BBS by typing ATDT basementbbs.ddns.net:9000 **RETURN**
1. If you are logging into Southern Amis, enter your handle and your password. If you are a new user, then enter NEW for your password.
1. If you are logging into the Basement BBS, then enter your alias (handle) and your password. If you are a new user, then enter NEW for your alias.
1. Once logged in, press ? for a list of BBS commands. 
1. Try some of these BBS commands.
1. When you are ready to log out, press G from the main prompt and following the logout instructions.
1. Once logged out, #FujiNet should respond with NO CARRIER.
1. Test done. Power down Atari.

## Expected Result

* WiFi Modem should be able to properly respond and connect/interact to southernamis.ddns.net and basementbbs.ddns.net:9000 BBSs.

## Resources

* More information on connecting to Atari BBSs is available [here](https://www.southernamis.com/how-to-connect).
* A list of active Atari BBSs that your Fujinet can connect to is available [here](https://www.southernamis.com/atari-bbs-list).
