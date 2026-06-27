# ESP32-2432S028R Display and Touchscreen Setup

This page explains how to configure the display and touchscreen of the **ESP32-2432S028R** development board.

During the development of MyMeds, one of the first challenges was finding the correct hardware configuration for the display and touchscreen. Although documentation for this board exists, many ESP32-2432S028R boards are manufactured by different Chinese vendors, and the published pin assignments do not always match the actual hardware.

For this reason, I started with the available documentation and systematically tested different pin configurations until I found one that allowed both the TFT display and the touchscreen to operate correctly at the same time.

The configuration presented below has been successfully tested on my board and can be used as a reference for other developers using the same hardware.

---

# 1. Preparing Arduino IDE

Before installing the required libraries, ESP32 board support must be added to the Arduino IDE.

1. Open **Arduino IDE**.
2. Go to **File → Preferences**.
3. In **Additional Boards Manager URLs**, add:

```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```

4. Click **OK**.
5. Open **Tools → Board → Boards Manager**.
6. Search for **ESP32**.
7. Install **ESP32 by Espressif Systems** (latest stable version).

This allows Arduino IDE to recognise the ESP32 board and compile sketches correctly.

---

# 2. Required Libraries

The following libraries were required during the initial hardware tests.

| Library | Developer | Recommended Version | Purpose |
|----------|-----------|---------------------|---------|
| TFT_eSPI | Bodmer | Latest stable | Controls the TFT display |
| XPT2046_Touchscreen | Paul Stoffregen | Latest stable | Reads touchscreen input |
| TFT_eWidget *(optional)* | Bodmer | Latest stable | Provides additional widgets for TFT_eSPI |

---

# 3. TFT Display Pin Configuration

The display pins must be configured in the **User_Setup.h** file provided by the **TFT_eSPI** library.

The following configuration worked correctly with my ESP32-2432S028R board:

```cpp
#define TFT_MISO 12
#define TFT_MOSI 13
#define TFT_SCLK 14

#define TFT_CS   15
#define TFT_DC    2
#define TFT_RST   4

#define TFT_BL   21
#define TFT_BACKLIGHT_ON HIGH
```

---

# 4. Touchscreen Pin Configuration

Unlike the display, the touchscreen pins are configured directly in the project source code.

The following configuration was verified to work correctly:

```cpp
#define T_CS   33
#define T_IRQ  36
#define T_CLK  25
#define T_MISO 39
#define T_MOSI 32
```

The touchscreen can then be initialised as follows:

```cpp
#include <XPT2046_Touchscreen.h>

XPT2046_Touchscreen ts(T_CS, T_IRQ);

SPI.begin(T_CLK, T_MISO, T_MOSI);

ts.begin();
ts.setRotation(1);
```

---

# 5. Notes

The pin configuration shown above has been successfully tested on the ESP32-2432S028R board used during the development of MyMeds.

If your display and touchscreen are already working correctly, it is recommended **not to modify these pin assignments**, as different manufacturers often use different PCB layouts despite selling boards under the same commercial name.

---

# 6. Development Environment

Although the first hardware tests were performed using **Arduino IDE**, the final version of the MyMeds project was developed entirely using **PlatformIO**.

PlatformIO was chosen because it provides better dependency management, project organisation, version control integration and easier maintenance for larger projects based on multiple libraries such as LVGL.