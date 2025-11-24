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

## Problems with graphics and widgets 🚩

Once I got the screen and touchscreen working, I tried testing a simple one-button code. With the library I was using, `TFT_eWidget`, I had compilation problems and the touchscreen stopped working. So, I decided to switch to implementing the library shown in the best guide I found about the board I'm using: the `LVGL` library. 

### 📚 LVGL Library

This library is designed to create dynamic interfaces with widgets and graphics, which is what I was looking for for this project. At first, I was doing everything with ArduinoIDE, but when I tried to use this library, I had problems because it uses a lot of memory and requires performance that the Arduino platform was not able to support, causing it to crash. Because of this, I had to find an alternative and opted to use Visual Studio Code with the **`PlatformIO`** extension, which is a very comfortable and easy-to-use environment.  

When changing libraries, because LVGL also implements visuals in addition to touch, I had to regenerate all the necessary configuration files for it to work properly. At first, I had problems getting a simple centred sentence to display properly on the screen:

<img width="1200" height="396" alt="fallos_pantalla" src="https://github.com/user-attachments/assets/3cfd4474-893b-434d-9061-2de9a19f3778" />

I kept changing the configuration files, adding rotations, offsets, activating colour inversion, indicating the use of BGR, etc. With all that, the test code I had finally worked, displaying the phrase ‘Hello World!’ centred in white on a black background:

<img width="1200" height="396" alt="hello_world" src="https://github.com/user-attachments/assets/59bdaedb-28c9-4dd8-9ace-1b4e0561b9b5" />


Then I started to operate the touchscreen using this library with a code that would help me calibrate it. It would print the RAW values through the serial port so that I could then convert them to x and y coordinates on the screen. The first attempts did not detect the touch, leaving the library itself to handle that event, which led me to struggle with the touch configuration. Once I succeeded, I noted the RAW values I obtained when touching each corner of the screen and did the mapping, obtaining consistent values such as 0.0 in the upper left corner, which increase as you move away from that corner. Los valores RAW que obtuve fueron los siguientes:
```cpp
// Valores calibrados
#define RAW_X_MIN  130
#define RAW_X_MAX  3710
#define RAW_Y_MIN  250
#define RAW_Y_MAX  3840
```

#### ⁉️​ Issues with different versions of the library

All the tests and progress I have made so far have been with version 9.4.0 of the library, but this has some limitations, such as using custom external fonts. In my case, I was interested in using them because the maximum font size included in the library was 48px, and I was interested in larger sizes so that, for example, the time could be displayed in a way that was easy to see.

At that point, I had managed to display the logo centred and in colour for a few seconds and then add a start button that took you to the time and date. The result I obtained was as follows:

https://github.com/user-attachments/assets/b726911e-a5d2-42e7-a987-e4cde5cea281

It wasn't bad, but I knew it could be better, so I looked for a way to use external fonts that I could customise. In another section, I will explain how they are generated, but unfortunately, with this version of the library, I couldn't get it to display. Looking for a solution, I tried using an earlier version, 8.X.0, to try to improve the graphics and be able to use a tool to generate fonts that the latest versions of the library did not have. The latter is because the LVGL website itself has a generator for custom font files from your .ttf file, but the website generates them for LVGL 8. I tried other methods to generate them, but the same thing happened: the generated files were compatible with LVGL 8 and not LVGL 9. 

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
