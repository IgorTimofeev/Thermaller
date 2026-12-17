# About

This is a 3D-printable DIY thermal imager project based on the inexpensive MLX90640 sensor. 

### Key Features:
- Emissivity and reflected temperature configuration
- Histogram with automatic and manual range settings
- Adjustable measurement area with hot/cold spots
- Multiple color palettes with isotherms
- Custimizable units of measurement (C/F/K)
- Thermal image interpolation from 24x32 to 240x230 pixels
- Adjustable frame rate from 4 to 64 FPS

### Showcase

<img width="300" alt="IMG_20261217_141619_1" src="https://github.com/user-attachments/assets/e2611c7c-a0c9-4a7e-ab54-df8e21f0cf9e" />
<img width="300" alt="IMG_20261216_192311" src="https://github.com/user-attachments/assets/2a55e532-2361-47ef-967f-6c0daf02af90" />
<img width="300" alt="IMG_20261217_141730" src="https://github.com/user-attachments/assets/3c57cd4c-b22d-4685-b8b7-fd4b580c65aa" />
<img width="300" alt="IMG_20261216_042314" src="https://github.com/user-attachments/assets/e04c266c-1be0-407e-b50f-331dbb7a4dd2" />

# Assembly guide

First, clone the repo. It's logically divided into MCU firmware and printing model files. Be sure to **update the submodules** - otherwise, you'll end up with empty directories

```
git clone https://github.com/IgorTimofeev/Thermaller.git
git submodule update --init --recursive --remote
```

...


