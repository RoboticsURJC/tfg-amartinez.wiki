This page explains how to generate and use custom TrueType fonts in **LVGL 8**.

During the development of MyMeds I needed font sizes larger than those provided by the default LVGL fonts, especially for displaying the current time on the main screen. After several unsuccessful attempts using LVGL 9, I finally migrated to **LVGL 8.4**, which allowed external fonts generated with **lv_font_conv** to be integrated successfully.

The following guide documents the complete procedure.

---

# 1. Install Node.js (Linux)

The easiest way to install Node.js on Debian or Ubuntu is by using the official NodeSource repository.

```bash
sudo apt update
sudo apt install -y curl

curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -

sudo apt install -y nodejs
```

Verify that the installation was successful:

```bash
node -v
npm -v
```

---

# 2. Install (or Run) lv_font_conv

The LVGL font converter can either be executed directly using **npx** or installed globally.

## Option A (Recommended)

Run directly without installation.

```bash
npx lv_font_conv -h
```

or

```bash
npx github:lvgl/lv_font_conv -h
```

---

## Option B

Install globally.

```bash
npm install -g lv_font_conv
```

or

```bash
npm install -g lvgl/lv_font_conv
```

Verify the installation:

```bash
lv_font_conv -h
```

---

### Linux dependencies

Some Linux distributions require additional native libraries.

```bash
sudo apt install -y \
build-essential \
pkg-config \
libcairo2-dev \
libjpeg-dev \
libpango1.0-dev \
libgif-dev \
libpng-dev
```

---

# 3. Download the Font

Download the desired TrueType font (.ttf) from:

https://fonts.google.com/

In my case I used **Montserrat Bold**.

---

# 4. Generate the LVGL Font

The following command generates a C source file compatible with LVGL.

Example:

```bash
npx lv_font_conv \
--font '/home/ana/Downloads/Montserrat/static/Montserrat-Bold.ttf' \
--size 46 \
--bpp 4 \
--format lvgl \
--lv-include lvgl.h \
--lv-font-name montserrat_46_bold \
--symbols '0123456789:ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyzáéíóúÁÉÍÓÚñÑ ,' \
--output '/home/ana/Documents/TFG/montserrat_46_bold.c'
```

If lv_font_conv was installed globally, simply remove **npx** from the command.

The generated file can now be added to the project.

---

## Binary Fonts

LVGL also supports generating binary fonts.

```bash
--format bin
```

These fonts can later be loaded at runtime.

Example:

```cpp
lv_font_t *font = lv_font_load("S:/MyFont.bin");
```

This approach is only useful if the project uses a filesystem such as LittleFS, FATFS or similar.

---

# 5. Add the Font to the Project

Place the generated source file inside the project.

Example:

```
/src/fonts/montserrat_46_bold.c
```

---

# 6. Configure LVGL

Inside **lv_conf.h**, enable custom fonts.

```cpp
#define LV_FONT_CUSTOM 1
#define LV_FONT_FMT_TXT_LARGE 1
#define LV_TXT_ENC LV_TXT_ENC_UTF8
```

For LVGL 8:

```cpp
#define LV_USE_FONT_FMT_TXT 1
```

Built-in fonts do not need to be enabled.

---

# 7. Create a Header File

Although optional, creating a header makes the font easier to use throughout the project.

Example:

```cpp
#pragma once

#include <lvgl.h>

#ifdef __cplusplus
extern "C" {
#endif

extern const lv_font_t montserrat_46_bold;

#ifdef __cplusplus
}
#endif
```

Place it inside:

```
/include/fonts/montserrat_46_bold.h
```

---

# 8. Use the Font

Include the header.

```cpp
#include "fonts/montserrat_46_bold.h"
```

Assign the font to any widget.

```cpp
lv_obj_set_style_text_font(
    label,
    &montserrat_46_bold,
    LV_PART_MAIN
);
```

Example:

```cpp
lv_obj_t *label = lv_label_create(lv_scr_act());

lv_obj_set_style_text_font(
    label,
    &montserrat_46_bold,
    LV_PART_MAIN
);

lv_label_set_text(
    label,
    "Hello World!"
);
```

---

# 9. Recommended Project Structure

```
project/
│
├── lv_conf.h
│
├── include/
│   └── fonts/
│       └── montserrat_46_bold.h
│
└── src/
    ├── main.cpp
    ├── ui.cpp
    └── fonts/
        └── montserrat_46_bold.c
```

---

# Notes

- This procedure was tested using **LVGL 8.4**.
- At the time of development, the official LVGL font converter generated fonts compatible with LVGL 8 but not with LVGL 9.
- Using custom fonts significantly improved the readability of the MyMeds interface, especially for the clock and large status labels.

---

# Related Pages

- **[ESP32-2432S028R Display and Touchscreen Setup](https://github.com/RoboticsURJC/tfg-amartinez/wiki/ESP32%E2%80%902432S028R-Display-and-Touchscreen-Setup)**
- **[LVGL Migration and Configuration](https://github.com/RoboticsURJC/tfg-amartinez/wiki/LVGL-Migration-and-Configuration)**
- **[ESP32 User Interface Development](https://github.com/RoboticsURJC/tfg-amartinez/wiki/Board-Interface-Development)**
