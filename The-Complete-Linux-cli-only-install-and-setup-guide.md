I wrote this document after having to setup and flash a FN using a Macbook M1 in a remote location- and failing. The VSC install of PIO and the ESP32 platform is just way too slow and error-prone. 
This is how to do it all in Linux from the shell. I do install Sublime Text to used as a text editor because I enjoy having that to quickly edit files- it's not as slow as VSC.

# Linux CLI Only Fujinet Setup and Build Guide
September 2023

Suitable for any UNIX style system- just update for your local packages and paths!

## Setup Host

* Have a UNIX style system. This has specific examples in Ubuntu, but works for any UNIX style system as long as you adjust
* If you have nothing but an older laptop: download and copy Ubuntu LTS onto a USB stick
  * boot laptop and install full Ubuntu Desktop


## Configure Linux

```
sudo apt update  && sudo apt upgrade
sudo addgroup `whoami` dialout
newgrp dialout
sudo snap install sublime-text --classic

sudo apt install git curl python3.10-venv -y

sudo update-alternatives --config editor
[choose wisely]

[reboot]
```

## Install PIO and Platform
With the UNIX system setup and reasonably and minimally configured it's time to install the PIO build system. It's all python.
PIO should always be installed in your home directory.

* Pull down the PIO installer from PlatformIO
```
cd ~
curl -fsSL -o get-platformio.py https://raw.githubusercontent.com/platformio/platformio-core-installer/master/get-platformio.py
```

* run the installer
```
python3 ./get-platformio.py

[a bunch of things will install....]
```

* Ensure the pio command is in your PATH
```
export PATH=$PATH:~/.platformio/penv/bin
```

* Now use the PIO command to install our 'platform' i.e. the ESP32 chip which is on the FujiNet
```
pio platform install espressif32

[more things will install]
```

If you add this line to the end of your .bashrc you'll always have pio around:
```
export PATH=$PATH:~/.platformio/penv/bin
```

## Get and Setup FujiNet
Now we have PIO installed grab the FujiNet main firmware repo- and the apps repo for some fun later on...

I keep all my github repos in a sub-folder called 'code' as you see below. Feel free to use whatever folder structure you are comfortable with. Note: The PIO installation should always be from your home directory top-level, the FujiNet code repo can be anywhere.

```
mkdir code
cd code
git clone https://github.com/FujiNetWIFI/fujinet-platformio.git
git clone https://github.com/FujiNetWIFI/fujinet-apps.git

cd fujinet-platformio/
cp platformio-sample.ini platformio.ini

[edit platformio.ini]
[choose one platform to build - you must do this]

> Mac Note - change the serial device in platformio.ini to something like:

   /dev/cu.usbserial-XX (the XX may be unique to your system)


./build.sh -help
[shows the commands available in the amazing build.sh script]

./build.sh -b
[just builds - good for a test]

./build.sh -fum
[builds and flashes the FW, Image and then monitors the FN for debug output]

[FW should flash, boot and try to find a wifi connection.]

If you cannot setup wifi via CONFIG manually create a fnconfig.ini file on a SD card using your modern laptop and setup your local wifi
credentials.

DONE
```

If you need to create a fnconfig by hand check out:

[[Sample-FNCONFIG.INI]]


That's all. This to me is significantly faster than messing around with VSC- especially on a slower (older) laptop.


-andy
