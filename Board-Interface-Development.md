# How to operate the screen and touch function of the ESP32-2432S028R

To get the screen and touchscreen to work, I had to research which manuals and user guides existed for my board model. As it was a Chinese manufacturer, even though I found a [manual](https://soporte.lab1.tech/knowledgebase.php?article=3), it did not mean that the pins would match those on my board, as it was a different Chinese manufacturer. Therefore, starting with the pins I found in the following manual, I tried other combinations until I found the right ones that made my screen work. The same thing happened with the touchscreen, and I kept changing them until I found the complete combination of pins that would finally make both the screen and the touchscreen work well at the same time. Obviously, the pins for the screen and the touchscreen could not match in order to work.

## 0️⃣ Prepare Arduino IDE for ESP32
Before installing the libraries, make sure you have ESP32 support in your Arduino IDE:

1. Open Arduino IDE.
2. Go to **File → Preferences**.
3. In **“Additional Boards Manager URLs”**, add the following JSON link:
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
4. Click **OK**.
5. Then go to **Tools → Board → Boards Manager…**
6. Search for **ESP32** and install **“esp32 by Espressif Systems”** (latest stable version).

> This allows the IDE to recognize your ESP32 and compile sketches correctly for your board.

## 1️⃣ Required libraries
On the other hand, as is usual with Arduino boards, certain libraries must be installed for them to work. Some of the libraries were listed in the manual, and others I had to search for, so I will list them all here with their respective versions and developers:

| Library                | Developer       | Recommended version | Function / Use                                 |
| ---------------------- | --------------- | ------------------  | ---------------------------------------------- |
| TFT_eSPI               | Bodmer          | Latest stable       | Controls the TFT display (graphics and text)   |
| XPT2046_Touchscreen    | Paul Stoffregen | Latest stable       | Manage touchscreen input                       |
| (Optional) TFT_eWidget | Bodmer          | Latest stable       | Enables advanced widgets and graphics on the TFT display |

## 2️⃣ Pins configuration
In the case of the screen pins, they had to be registered in the screen configuration code User_Setup.h from the TFT_eSPI library. These are the ones that finally worked for my board:

```cpp
#define TFT_MISO 12
#define TFT_MOSI 13
#define TFT_SCLK 14
#define TFT_CS   15  // Chip select control pin
#define TFT_DC    2  // Data Command control pin
#define TFT_RST   4  // Reset pin (could connect to RST pin)
#define TFT_BL   21
#define TFT_BACKLIGHT_ON HIGH
```



On the other hand, the touch pins must be indicated in the code that is uploaded to the board, which I have provided below:

```cpp
#define T_CS   33   // Touch chip select
#define T_IRQ  36   // Touch interrupt
#define T_CLK  25   // Touch SPI clock
#define T_MISO 39   // Touch MISO
#define T_MOSI 32   // Touch MOSI
```

In the code, it is initialised as follows:

```cpp
#include <XPT2046_Touchscreen.h>
XPT2046_Touchscreen ts(T_CS, T_IRQ);

SPI.begin(T_CLK, T_MISO, T_MOSI);
ts.begin();
ts.setRotation(1);
```

> It is important **not to change these pins** if your screen is already working, as this configuration has been verified.


---

# ⬇️ ALTERNATIVE ⬇️


## 🔄 Optional: Installing ESPHome
> ⚠️ Note: This section is optional. Use ESPHome only if you do not want to use Arduino IDE.

ESPHome is used to use graphics and connect the device to Home Assistance if necessary. I found this interesting, and I decided to do it the same way. In short, ESPHome is a tool that reads a configuration file and creates custom firmware that you can then upload to your ESP32 or ESP8266 with their connected sensors.

To install this tool I used the following method through a virtual environment:

1️⃣ Create a virtual environment in a folder called esphome_env:

`python3 -m venv esphome_env`

2️⃣ Activate the virtual environment:

On Linux/macOS:

`source esphome_env/bin/activate`

On Windows (PowerShell):

`esphome_env\Scripts\Activate`

3️⃣ Install ESPHome within the virtual environment:

`pip install esphome`

All ESPHome documentation can be found at the following link: [ESPHome](https://esphome.io/)
