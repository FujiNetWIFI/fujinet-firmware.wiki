* [Overview](#overview)
* [Setting up TNFS on Raspberry Pi or Linux](#setting-up-tnfs-on-raspberry-pi-or-linux)
* [Setting Up TNFS On Windows 10](#setting-up-tnfs-on-windows-10)
* [Setting Up TNFS On MacOS](#setting-up-tnfs-on-macos)
* [Allow TNFS Access to the World](#allow-tnfs-access-to-the-world)
* [TCP on TNFS](#TCP-on-TNFS)

# Overview

One of FujiNet's core features is its ability to access system disk images from a TNFS server.  We use a slightly updated version of the TNFSD server created for the Spectranet project. TNFS communicates over UDP Port 16384. Please see our fork of the project to build your own: https://github.com/FujiNetWIFI/tnfsd

This TNFS server now support TCP connections, and falls back to UDP if that fails.

The TNFSD code found in the project's `tnfs/tnfsd` directory has been built and tested with current versions of Linux and Windows (using MSYS2). It should also build on macOS and BSD derivatives, although only minimal testing has been done outside Linux and Windows.  

The project has current builds of the 64-bit Linux ("`tnfsd`") and 64-bit Windows ("`tnfsd.exe`") binaries included in the `tnfs/tnfsd/bin` directory.  

Recent builds for Linux/RasPi/Mac/Windows can also be found on the [FujiNet.online Download Page](https://fujinet.online/download/).   

FujiNet has been tested accessing a TNFS server both on a local network and [across the internet](#allow-tnfs-access-to-the-world).

# Setting up TNFS on Raspberry Pi or Linux

## Easy
Steve Boswell (@a8bit) has produced a pre-made Raspberry Pi image, which automatically sets up a TNFS server. Simply follow the instructions here:
https://atari8bit.net/projects/software/fujinet-tnfs-server-image/

## Advanced
* Install raspbian lite
* Run raspi-config
* Set your hostname.
* Set gpu memory to 16MB
* Enable SSH if wanted
* Set locale/timezone
* Enable/set WiFi in raspi-config if needed.
* exit raspi-config
* sudo -i
* apt-get install git
* apt-get install samba samba-common-bin
* git clone https://github.com/FujiNetWIFI/spectranet.git
* cd spectranet
* cd tnfs/tnfsd
* make OS=LINUX DEBUG=Y
* sudo cp bin/tnfsd /usr/local/sbin
* useradd -m tnfs
* mkdir -p /tnfs
* chown tnfs:tnfs /tnfs
* create file /etc/systemd/system/tnfsd.service and add into it:
```
[Unit]
Description=TNFS Server
After=remote-fs.target
After=syslog.target

[Service]
User=tnfs
Group=tnfs
ExecStart=/usr/local/sbin/tnfsd /tnfs

[Install]
WantedBy=multi-user.target
```

* edit /etc/samba/smb.conf and add to bottom:
```
[tnfs]
        path = /tnfs
        writeable = Yes
        create mask = 0777
        directory mask = 0777
        public = yes
        force user = tnfs
        force group = tnfs
```
* systemctl daemon-reload
* systemctl enable tnfsd
* systemctl start tnfsd
* systemctl restart smbd
* verify that you can access the share on your tnfs from the desired hostname

# Setting Up TNFS On Windows 10

Give your Windows 10 PC a machine name, static IP address, and other values appropriate for your network. Typically a private home network will be in the “192.168.x.x” range, but there are other private ranges as well.  

Download the pre-compiled binary FujiNet version of the TNFSD server.  
[https://fujinet.online/download)

(Optional) Note that you can find the custom FujiNet tnfsd source code on Github if you want to build it yourself (and customize it). 
[https://github.com/FujiNetWIFI/spectranet/tree/master/tnfs/tnfsd](https://github.com/FujiNetWIFI/spectranet/tree/master/tnfs/tnfsd)

Create a folder on the Windows 10 box named “C:\tnfsd”. Put the downloaded tnfsd.exe file in this folder. This is the server software.

Create a folder on the Windows 10 box named “C:\tnfsroot”. This is where you would put subfolders and Atari 8-bit disk images, etc.  

On the Windows 10 box, right click Start. Click Search and enter “Firewall”. Click on “Allow an app through firewall”. Click on “Change settings”, then click on “Allow another app…”. Click “Browse…” and browse to the “C:\tnfsd\tnfsd.exe” file and click “Open”, then click “Add”. Next to the newly added “tnfsd.exe” app, check both the “Private” and “Public” checkboxes.   

Right click Start, then click Computer Management. Click Task Scheduler. Click Create a Basic Task. Name it “TNFSD”. Set the trigger to “When the computer starts”. Set the action to “Start a program”. Browse to the “C:\tnfsd\tnfsd.exe” file and give it an argument of “C:\tnfsroot”. Check “Open the Properties dialog for this task when I click Finish”. When the properties open, select “Run whether user is logged on or not”, and “Run with highest privileges”. Click “Ok”. Reboot.

At this point, the TNFS server should be set up for your internal network. You should be able to enter the IP address of the TNFS server into the Fujinet and be able to browse and load files from the “C:\tnfsroot” folder that exist on the Windows 10 PC.

Once you have your TNFS server working, lock it down. Create a new user that has read only access to the tnfsroot folder, then make that new user the user account that runs the task created above and uncheck "Run with highest privileges". 

# Setting Up TNFS On MacOS

Need Info, but it works.

# Allow TNFS Access to the World

To make your TNFS server available on the public internet, on your router, configure “Port Forwarding” for UDP 16384 to the IP address of the local TNFS host machine. If you have a domain name and it is configured to point to your external IP address, you should be good. If you do not have a domain name registered and configured, use https://whatismyipaddress.com/ to get your external IP address. To test from an external Fujinet device, enter either your domain name or external IP address into an external Fujinet and try to browse/load files from your TNFS server.

# TCP on TNFS
Q&A

I have what is hopefully a simple question. I have upgraded to the 1.3 firmware and compiled the latest tnfsd. My tnfsd server is not available outside of my network. Here are my two questions:

1. Do I need to do anything to have tnfsd use TCP connections?
2. Will connecting via TCP allow me to turn back on the sleep mode on my Mac? Even if you run Windows or Linux, I assume the same situation applies.


Re: question 1 - in the 1.3 firmware the TCP for CONFIG is activated by default, if only the server supports it (and the newest version of the tnfsd does).

If TCP is not supported by the tnfsd server (or e.g.: the TCP 16384 port is blocked by firewall), firmware 1.3 will fallback to UDP.
 You can also force using TCP (and disable UDP fallback) by adding _tcp. prefix to the hostname, e.g.: _tcp.192.168.1.12. However adding this prefix usually is not required. This is only useful if you want to make sure that it's the TCP protocol which is used, not UDP.

Also: tnfsd logs every new TCP connection, so you can confirm which protocol is used by watching the server output.


## TNFS Python Client

Can the tnfs python script be adapted (or maybe it just does it) to work with tcp vs udp, then you can have accurate timings of the same resource from the same site from both protocols so you're comparing apples with apples?

Already done 🙂

It'll behave similarly to Fujinet, so it'll try to autodetect TCP/UDP. Also, --tcp and --udp switches can be used to force using a specific protocol.

https://github.com/FujiNetWIFI/spectranet-tnfs-fuse

Sample Usage:
```
python3 tnfs_client3.py tnfs.fujinet.online
```