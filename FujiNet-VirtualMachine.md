Using the [FujiNet VirtualMachine](https://vm.fujinet.online) makes it possible to try out a FujiNet device on either an Atari or Apple II computer without having to purchase any hardware.  

## VM Features

The VM is built as a VirtualBox OVA appliance file which should be able to be importad into VirtualBox version 6 or 7.  The VM includes the following functionality currently: 

- Debian 12 Linux with the XFCE 4 desktop environment
- Altirra Atari emulator installed & run via Wine (Desktop Launcher)
- AppleWin Apple II emulator installed using native Linux port (Desktop Launcher)
- FujiNet PC for Atari plus `netsio` bridge emulator for connecting Altirra to the virtual FujiNet (starts automatically)
- FujiNet PC for Apple for connecting AppleWin to the virtual FujiNet (starts automatically)
- Epiphany web browser for connecting to the virtual FujiNet device's web UI

## Download the VM

The latest build of the VM can be [downloaded here](https://mega.nz/folder/4L03hKRL#L1GOblpv8xbHROaKIPb1xg) (~3.6GB file)

## Importing the VM

The easiest way to import the OVA into VirtualBox is by using the GUI:

1. From the `File` menu, select `Import Appliance...`
1. Select the OVA file that was downloaded & click `Next`

    ![import-ova-1](https://github.com/FujiNetWIFI/fujinet-firmware/assets/1457764/f4ad6c72-2856-474a-a7fe-cd601c036b4d)

1. Optionally change the `Machine Base Folder` on the following page to where you'd like to store the imported VM.  Most other items on this page are just informational & can be left as is.

    ![import-ova-2](https://github.com/FujiNetWIFI/fujinet-firmware/assets/1457764/eed4bce0-26f3-489b-a765-e3df7b0b3ae8)

1. Click `Finish` & wait for the VM to be imported

Once the VM has been imported the various settings can be customized to your liking.  However, the VM should work without any modifications.  If more memory is available it will make a noticeable performance difference to increase the VM's allotted RAM as much as possible.

See other technical notes in the documentation available in the project's repo at https://vm.fujinet.online.

## Usage

After starting the VM you will be presented eventually with a login screen.  The following user credentials have been setup & has the ability to use unrestricted `sudo` without the need of a password.

- Username: `fujinet`
- Password: `online`

To start either Altirra or AppleWin, simply double-click on the appropriate Desktop Launcher icons.  While it's possible to run both at the same time, performance may suffer significantly.

![vm-desktop](https://github.com/FujiNetWIFI/fujinet-firmware/assets/1457764/5ec88465-54c3-45f3-9e57-3078b2db9374)

To manage FujiNet hosts & mounts use the virtual FujiNet's web UI's.  The web browser can be launched from the dock at the bottom of the screen or via `Applications -> Internet -> Web` menu item.  The following shows the web browser launcher in the dock at the bottom of the screen (NOTE: this dock will automatically hide if there is a window behind it - simply hover your mouse over the bottom edge of the window for it to pop up):

![launch-web-browser](https://github.com/FujiNetWIFI/fujinet-firmware/assets/1457764/f584b0df-492e-4259-bef8-1f4242a958c3)

The web UI will only work once the appropriate emulator has been started.  Open the web browser application & navigate to one of the following URLs:

- Atari - http://localhost:8000 
- Apple - http://localhost:8001

![atari-fujinet](https://github.com/FujiNetWIFI/fujinet-firmware/assets/1457764/8be73d95-12cf-4d89-956f-c94aa54f45d8)

![apple-fujinet](https://github.com/FujiNetWIFI/fujinet-firmware/assets/1457764/8c130aaf-b789-4770-9892-8f58fd04ad57)

## Building & Contributing

The FujiNet VirtualMachine is built using [Packer](https://packer.io) in a fully scripted fashion so it can be relatively easy to make updates/changes.  For details on the construction of the VM, visit the [fujinet-vm GitHub Project](https://vm.fujinet.online).