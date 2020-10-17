So you've [gotten your FujiNet connected](https://github.com/FujiNetWIFI/fujinet-platformio/wiki/FujiNet-Quickstart-Guide) and now you want to try doing something with the `N:` network device?  This quickstart guide will help you dip your toes into it via BASIC, and is _by no means_ meant to be a comprehensive overview of everything you can do with it, or how it all works.

# Using _F-tools_ and _N-tools_

There are a variety of stand-alone programs, which can be invoked on the Atari itself, to operate the #FujiNet. They may be run from a command-line DOS such as _SpartaDOS_ (e.g., `FLS 1` to show files on the TNFS host (or micro-SD card) on slot 1), or from a menu-driven DOS such as _Atari DOS 2.5_ or _MyDOS_ (e.g., `[L]`oad `FLS.COM`, and then enter "`1`" at the prompt).

The [fujinet-sd-card](https://github.com/FujiNetWIFI/fujinet-sd-card) collection contains these tools, and much more, which you may place on a micro-SD card inserted into your #FujiNet and mount onto one or more drive slots.

The tools are available...
- in a stand-alone disk image (`fnc-tools.atr`) which contains no DOS; therefore, it is not bootable, and (unless you're using a cartridge-based DOS like _Sparta DOS X_) you'll want to:
  - insert it into drive slot #2 (`D2:`) or higher
  - insert a bootable DOS disk image into drive slot #1 (`D1:`)
- within disk images containing a variety of popular Atari DOSes (_Atari DOS_, _BW-DOS_, _DOS XL_, _MyDOS_, _SpartaDOS_, etc.), found within the _DOS_ subdirectory

Consult the [fujinet-config-tools README](https://github.com/FujiNetWIFI/fujinet-config-tools/blob/master/README.md) for information on each command.

# Programming with the `N:` device

Atari BASIC will be used here (and compatible BASICs, like _TurboBASIC XL_ should work), but the concepts should work in other languages like _C_, _Pascal_, _Action!_, etc.

So, boot your Atari with BASIC enabled, or an _Atari BASIC_ cartridge installed (400/800/1200XL models), or fire up _TurboBASIC XL_.

## WIP

**Work in progress**

# Further Reading

Much more complete documentation on the `N:` device can be found on this wiki, starting with ["N: Theory of Operation"](https://github.com/FujiNetWIFI/fujinet-platformio/wiki/N:-Theory-of-Operation).