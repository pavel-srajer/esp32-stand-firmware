# esp32-stand-firmware

**Česky** · [English](#english)

Hotový firmware pro stojánek s displejem na ESP32-S3 Super Mini (displej 2,1" GC9B72, 360 × 360). Repozitář obsahuje jen vydání, zdrojový kód je soukromý.

- **Aktualizace přes WiFi (OTA):** zařízení si samo kontroluje [nejnovější vydání](https://github.com/pavel-srajer/esp32-stand-firmware/releases/latest) a stahuje soubor `firmware-ota-ESP32-S3-GC9B72-vX.Y.Z.bin`. Nic nestahuj ručně.
- **První nahrání přes USB:** z [nejnovějšího vydání](https://github.com/pavel-srajer/esp32-stand-firmware/releases/latest) stáhni `esp32-s3-gc9b72-vX.Y.Z.zip`, rozbal ho a postupuj podle `NAHRANI.txt` (soubor `firmware-full-…bin` se nahrává na adresu `0x0` přes [esptool-js](https://espressif.github.io/esptool-js/) v Chrome nebo Edge).

## English

Ready-made firmware for the display stand on an ESP32-S3 Super Mini (2.1" GC9B72 display, 360 × 360). This repository holds only releases; the source code is private.

- **Over-the-air updates:** the device checks the [latest release](https://github.com/pavel-srajer/esp32-stand-firmware/releases/latest) itself and downloads `firmware-ota-ESP32-S3-GC9B72-vX.Y.Z.bin`. Nothing to download by hand.
- **First flash over USB:** download `esp32-s3-gc9b72-vX.Y.Z.zip` from the [latest release](https://github.com/pavel-srajer/esp32-stand-firmware/releases/latest), unzip it and follow `NAHRANI.txt` (the `firmware-full-…bin` file goes to address `0x0` with [esptool-js](https://espressif.github.io/esptool-js/) in Chrome or Edge).
