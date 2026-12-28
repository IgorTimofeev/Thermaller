# About

This is a 3D-printable DIY thermal imager project based on the inexpensive `MLX90640` sensor, `ESP32-S3` MCU and `ST7789` display.

### Key Features:

- Emissivity and reflected temperature configuration
- Histogram with automatic and manual range settings
- Oscillogram with a customizable data source and refresh rate
- Adjustable measurement area with hot/cold spots
- Audible triggers with overheat/overcooling detection
- Image capturing and gallery view
- Multiple color palettes with isotherms
- Customizable units of measurement (C/F/K)
- Thermal image interpolation from 24x32 to 240x230 pixels
- Adjustable sampling rate from 4 to 64 Hz
- Fuckingly smooth UI with 60+ FPS thanks to the [YOBA](https://github.com/IgorTimofeev/YOBA) framework

### Showcase

<img width="300" alt="IMG_20261223_164715" src="https://github.com/user-attachments/assets/69aeb5a7-3d20-482d-aa2f-b220891ed686" />
<img width="300" alt="IMG_20261216_042314" src="https://github.com/user-attachments/assets/e04c266c-1be0-407e-b50f-331dbb7a4dd2" />
<img width="300" alt="IMG_20261216_042508" src="https://github.com/user-attachments/assets/b5fa07d5-f644-4fcf-a008-9689af77fa9b" />
<img width="300" alt="IMG_20261223_164556" src="https://github.com/user-attachments/assets/fe9ce889-1c37-450e-80be-650f9a4c0abb" />
<img width="300" alt="IMG_20261216_192311" src="https://github.com/user-attachments/assets/2a55e532-2361-47ef-967f-6c0daf02af90" />
<img width="300" alt="IMG_20261217_141730" src="https://github.com/user-attachments/assets/3c57cd4c-b22d-4685-b8b7-fd4b580c65aa" />

# Assembly guide

First, you'll need to buy a lot of stuff. However, just to play around and believe in yourself,
you'll need only ESP32, a thermal module and a screen. Something like this:

<img width="300" alt="IMG_20260514_191308" src="https://github.com/user-attachments/assets/620e4be9-a6d0-4340-9e38-1f9b86fb56fd" />

Next, clone the repo. It's logically divided into MCU firmware and model files for printing.
Be sure to **update the submodules** - otherwise, you'll end up with empty directories.

```
git clone https://github.com/IgorTimofeev/Thermaller.git thermaller_project_location
cd thermaller_project_location
git submodule update --init --recursive --remote
```

To build the firmware from sources, you'll need the ESP-IDF framework, version `6.0`.
All parameters like pinout and I2C/SPI frequencies are located in the `Config.hpp` file.
Feel free to change the values to match what you used when soldering.
The minimal set of commands should look something like this:

```bash
esp_idf_location\export.ps1
cd thermaller_project_location
idf.py build flash monitor
```

After flashing the firmware, you should at least be able to see your hot muscular body on the display.
Something like this:

<img width="300" alt="IMG_20260515_233600" src="https://github.com/user-attachments/assets/9a63a829-5b5a-4c95-9340-7480a71f5d48" />

If everything's working, you can continue to printing the case,
connecting the charger, and so on. If something isn't working... git gud and try to fix 🥰

### Full list of required stuff

| Name          | Amount | Remarks  |
| ------------- | ------------- |---|
| ESP32-S3 nano | 1 pcs | -  |
| MLX90640-BAB thermal sensor| 1 pcs| BAB have FOV of 55°, and BAA have 110°. For handheld thermal imaging puproses narrower one is just more comfortable  |
| TZT 2.4" display module with ST7789 controller | 1 pcs| -  |
| KY-023 joystick | 1 pcs  | Can be also searched as "Arduino joystick"  |
| 12085 16R passive buzzer | 1 pcs | Required for audible effects |
| 102540 3.7 V li-ion battery| 1 pcs | - |
| TZT TP4056 1S battery charger module| 1 pcs | -  |
| 300 kΩ and 100 kΩ resistors | 2 pcs | Used in voltage divider to measure battery charge |
| 2N3904 NPN transistor | 1 pcs | Activates voltage divider |
| SS12D00 power switch | 1 pcs | - |
| 28-30 AWG wires| ~1 m| - |
| PLA plastic for printing| ~200 g| -  |
| M2x8mm (OD 3.5) threaded inserts| 8 pcs| Inner diameter: 2 mm, outer diameter: 3.5 mm, length: 8mm |
| M2x10 torx screws| 8 pcs| Diameter: 2 mm, length: 10mm |

Once you're done printing the case, I don't think you'll have any more
problems with assembly. But here are a few photos for reference:

<img width="300" alt="IMG_20260520_174503" src="https://github.com/user-attachments/assets/e520aa9e-5345-4d89-9269-35009778dfeb" />
<img width="300" alt="IMG_20260520_185612" src="https://github.com/user-attachments/assets/29bd1b80-9317-436e-bd16-95fe8e94196c" />
<img width="300" alt="IMG_20260518_001649" src="https://github.com/user-attachments/assets/5abf6ae9-0f7a-4c87-b901-628e105b1213" />
<img width="300" alt="IMG_20260518_160302" src="https://github.com/user-attachments/assets/8eed385e-553c-4061-b87a-846a7636e75a" />
<img width="300" alt="IMG_20260520_185423" src="https://github.com/user-attachments/assets/d9f5ee77-1261-4618-b1d4-38d45ce89362" />
<img width="300" alt="IMG_20260520_183613" src="https://github.com/user-attachments/assets/2c736db6-d693-4bcc-9ef8-6965a9edf121" />
<img width="300" alt="IMG_20260520_173031" src="https://github.com/user-attachments/assets/f67fae14-1f95-4428-b29e-388b88198a12" />

