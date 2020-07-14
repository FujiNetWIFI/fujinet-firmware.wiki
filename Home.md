Welcome to the #fujinet wiki!
=============================

[[What-is-FujiNet?]]

More stuff to come, but for now:
[The Original GoogleDoc](https://github.com/tschak909/atariwifi/wiki/The-Original-GoogleDoc)

User Documentation
------------------
* [[CONFIG Users Guide]]
* [[Using the N: Device]]

Hardware
----------
Details on each hardware revision available [here](https://github.com/FujiNetWIFI/atariwifi/wiki/Prototype-Board-Revisions) which includes images & some schematics. Detailed hardware information when made available will be in the [hardware repo](https://github.com/FujiNetWIFI/fujinet-hardware/). Do you have a board? Please put in your info into [The Hacker List](Hacker-List)

Programming Info
----------------
The current device ID for #FujiNet is $70. These commands affect operation of the network adapter, and are used for various functions ranging from connecting TCP sockets, to altering wireless network parameters.

* [SIO Commands for Device $70 - #FujiNet Control](SIO-Commands-for-Device-ID-$70)
* [SIO Commands for Devices $71 - $78 - N: Network Adapter](SIO-Commands-for-Device-IDs-$71-to-$78)
* [CIO Commands for N: Device](CIO-Commands-for-N-Device)
* [[Additional Commands for R: Devices]]

Development Info
----------------

* [[Active Branches]]
* [[Printer Emulation]]

### PLATFORM.IO code bring-up
The PLATFORM.IO version of the code is also ready for a wider group of testers, which combines all of the individual Arduino tests into a single firmware, and this will be the production firmware.

[[Board Bring up for PLATFORM.IO code]]

### Useful External Documentation
Links to external documents/sites that are related to #FujiNet development.

[[Useful External Documentation]]

Info For Testers
----------------
* [[Testing Plan]]

Setting up a TNFS Server
------------------------
If you want to be able to expose files to #FujiNet users (e.g. for D: device use), you can set up a TNFS server.

[[Setting up TNFS on a Raspberry Pi]]