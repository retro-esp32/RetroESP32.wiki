# First Run
> Firmware Update

Download the [SD card](https://github.com/retro-esp32/RetroESP32/raw/Software/SD%20Card/SDCARD.zip) Skeleton

Place the Unzipped folders (Odroid and Roms) into the root of the SD Card
* [See here for full description](https://github.com/retro-esp32/RetroESP32/wiki/Firmware-SD-Card)
* [See here for file types and extensions](https://github.com/retro-esp32/RetroESP32/wiki/Firmware-ROMS)

Your SD Card root directory will be as the list below

```
- odroid
  - data
  - firmware
- roms
  - a26
  - a78
  - c64
  - col
  - gb
  - gbc
  - gg
  - lynx
  - nes
  - pce
  - sms
  - spectrum
```

Place the [latest release](https://github.com/retro-esp32/RetroESP32/blob/Software/Firmware/Releases/retro-esp/Retro%20ESP32.fw) into the ```odroid/firmware``` folder

*note:* The above firware file is specific to the Retro ESP32 PCB, if you are using a standard Odroid Go, please use [this file](https://github.com/retro-esp32/RetroESP32/blob/Software/Firmware/Releases/odroid-go/Retro%20ESP32.fw)

## Process

| Image | Description |
| ----- | ----- |
| ![Retro ESP32](Assets/Setup/IMG_2258.jpg) | Prepared SD Card |
| ![Retro ESP32](Assets/Setup/IMG_2260.jpg) | Insert SD Card |
| ![Retro ESP32](Assets/Setup/IMG_2261.jpg) | Press 'A' to restart |
| ![Retro ESP32](Assets/Setup/IMG_2262.jpg) | Select 'Retro ESP32' Firmware |
| ![Retro ESP32](Assets/Setup/IMG_2263.jpg) | Press 'A' to Confirm 'Retro ESP32' |
| ![Retro ESP32](Assets/Setup/IMG_2264.jpg) | Firmware will begin to Verify |
| ![Retro ESP32](Assets/Setup/IMG_2265.jpg) | Firmware will go through Erase / Write stages (8 all together) |
| ![Retro ESP32](Assets/Setup/IMG_2266.jpg) | Once complete, your Retro ESP will restart |
| ![Retro ESP32](Assets/Setup/IMG_2267.jpg) | Your new 'Launcher' |
| ![Retro ESP32](Assets/Setup/IMG_2268.jpg) | Use buttons to navigate |
