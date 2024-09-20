### PlatformIO General Documentation
FujiNet uses the PlatformIO cross-platform development environment to ease firmware development. PlatformIO is currently built on libraries, tools, and extensions to Microsoft Visual Studio Code.

[PlatformIO General Documentation](https://docs.platformio.org/)

### ESP-IDF Documentation
FujiNet is built on Espressif's "IoT Development Framework", or ESP-IDF for brevity. Note that the documentation web site defaults to the latest available version of the framework, and this is sometimes a pre-release version not yet available to PlatformIO users. Make sure you choose the "latest stable" version from the menu hidden at the bottom-left of the page. The "latest prerelease" version is usually chosen by default.

[ESP-IDF Documentation](https://docs.espressif.com/projects/esp-idf/)

### PlatformIO ESP-IDF Guidelines
PlatformIO provides specific documentation and notes on each of the platforms it targets, including ESP-IDF. These notes are useful in understanding the features and tools specific to ESP-IDF development on PlatformIO:

[PlatformIO ESP-IDF Framework Notes](https://docs.platformio.org/en/latest/frameworks/espidf.html)

### FreeRTOS Reference
_"ESP-IDF FreeRTOS is a FreeRTOS implementation based on Vanilla FreeRTOS v10.5.1, but contains significant modifications to support SMP. ESP-IDF FreeRTOS only supports two cores at most (i.e., dual core SMP), but is more optimized for this scenario by design.”_ - [ESP-IDF FreeRTOS Overview](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/freertos.html)

Here's a PDF of the FreeRTOS 10.0.0 reference manual:
[FreeRTOS 10.0.0 Reference Manual](https://www.freertos.org/media/2018/FreeRTOS_Reference_Manual_V10.0.0.pdf)

The following is a link to FreeRTOS documentation. The majority of it is applicable to the FreeRTOS used in ESP-IDF:
[FreeRTOS Documentation](https://www.freertos.org/Documentation/00-Overview)

Mastering the FreeRTOS Kernel - A Hands On Tutorial Guide (for FreeRTOS v10.6.2):
[Mastering the FreeRTOS Real Time Kernel](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book/releases/download/V1.1.0/Mastering-the-FreeRTOS-Real-Time-Kernel.v1.1.0.pdf)

### ESP-IDF Changes to FreeRTOS
_"This document provides information regarding the dual-core SMP implementation of FreeRTOS inside ESP-IDF.”_ - [FreeRTOS (IDF)](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/freertos_idf.html)

_"ESP-IDF provides multiple features to supplement the features offered by FreeRTOS. These supplemental features are available on all FreeRTOS implementations supported by ESP-IDF (i.e., ESP-IDF FreeRTOS and Amazon SMP FreeRTOS).”_ - [FreeRTOS (Supplemental Features)](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/system/freertos_additions.html)

### GNU Compiler Collection 8.2.0
ESP-IDF currently uses a GCC 8.2-based toolchain to build ESP32 binaries. This version of GCC supports the "C11" version of the C language and "C++14".

[GCC 8.2.0 Documentation](https://gcc.gnu.org/onlinedocs/8.2.0/)

### Espressif Bluetooth Documentation
Details on Espressif's Bluetooth implemenation.

[Espressif Bluetooth Documentation](https://www.espressif.com/sites/default/files/documentation/esp32_bluetooth_architecture_en.pdf)

### Altirra Hardware Reference Manual
Avery Lee's ([phaeron on AtariAge](https://atariage.com/forums/profile/16457-phaeron/)) invaluable documentation on practically every aspect of how Atari 8-bit machines work.

[Altirra Hardware Reference Manual](http://www.virtualdub.org/downloads/Altirra%20Hardware%20Reference%20Manual.pdf)
