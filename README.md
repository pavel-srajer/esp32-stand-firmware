# esp32-stand-firmware

**Česky** · [English](#english)

Hotový firmware pro stojánek s displejem na ESP32-S3 Super Mini (displej 2,1" GC9B72, 360 × 360). Repozitář obsahuje vydání (firmware pro aktualizaci přes WiFi a pro první nahrání přes USB) a [podrobný návod](https://pavel-srajer.github.io/esp32-stand-firmware/) v 7 jazycích: zapojení, nahrání a nastavení. Návod je i jako soubor [navod.html](navod.html).

- **Aktualizace přes WiFi (OTA):** zařízení si samo kontroluje [nejnovější vydání](https://github.com/pavel-srajer/esp32-stand-firmware/releases/latest) a stahuje soubor `firmware-ota-ESP32-S3-GC9B72-vX.Y.Z.bin`. Nic nestahuj ručně.
- **První nahrání přes USB:** z [nejnovějšího vydání](https://github.com/pavel-srajer/esp32-stand-firmware/releases/latest) stáhni `firmware-full-ESP32-S3-GC9B72-vX.Y.Z.bin`, v Chrome nebo Edge otevři [esptool-js](https://espressif.github.io/esptool-js/), klikni na Connect, do Flash Address napiš `0x0`, vyber soubor a klikni na Program. Nahrání přes USB maže nastavení.

## English

Ready-made firmware for the display stand on an ESP32-S3 Super Mini (2.1" GC9B72 display, 360 × 360). This repository holds the releases (firmware for WiFi updates and for the first flash over USB) and the [detailed guide](https://pavel-srajer.github.io/esp32-stand-firmware/) in 7 languages: wiring, flashing and settings. The guide is also available as the file [navod.html](navod.html).

- **Over-the-air updates:** the device checks the [latest release](https://github.com/pavel-srajer/esp32-stand-firmware/releases/latest) itself and downloads `firmware-ota-ESP32-S3-GC9B72-vX.Y.Z.bin`. Nothing to download by hand.
- **First flash over USB:** download `firmware-full-ESP32-S3-GC9B72-vX.Y.Z.bin` from the [latest release](https://github.com/pavel-srajer/esp32-stand-firmware/releases/latest), open [esptool-js](https://espressif.github.io/esptool-js/) in Chrome or Edge, click Connect, enter `0x0` in Flash Address, select the file and click Program. Flashing over USB erases the settings.
