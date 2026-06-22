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

After trying several methods, I finally managed to use external fonts using version 8.4.0 of LVGL. I had to find the right configuration to use them in the code, which I explain in the section below. Now that I've achieved this, I'm also better organising the code into modules for Wi-Fi, the clock, the home screen, etc., and this is what I currently have:


https://github.com/user-attachments/assets/0b944f96-4de3-45fb-aa7b-575f5b7ca1ca

---

As indicated in the section of the wiki where I discuss the development of the [electronic design](https://github.com/RoboticsURJC/tfg-amartinez/wiki/Electronic-Design), after soldering the necessary cables to the ESP32, problems arose with the operation of the developed interface. I tried to find out if it was a technical problem with amperage or something similar, and finally I moved on to see if it was a problem with the code. 

Apparently, the way I was generating the QR code and displaying the logo was not correct, and over time it ended up failing. I had to modify that and, once it was fixed, correct small errors in the rest of the screens I had designed so that they would look as they should. 

The screens I designed were for configuring the shots, i.e., when you press the ‘Shot configuration’ button, you go to the configuration home screen where the shots that are already configured are displayed and where you can add or edit shots. Then, whether you add or edit, you go to the configuration screen itself, where you indicate the time of the shot, whether it is repeated on any day (every day, weekdays or customised), whether or not to activate a reminder at the time indicated at the beginning and, finally, whether you want to receive a warning before the indicated time. 

I still need to adjust the functionality so that takes are only shown in the list if they are saved, adapt the list design, add a back button, and finish the take saving logic. At the moment, it looks like this:


https://github.com/user-attachments/assets/17a57292-8cda-4ad9-bf6f-3fb180cec141

---

Before continuing with the development of the interface, I tested the servo’s operation using the ESP32, connected to a power source rather than to the computer, as this is how it will actually work. I simply created a test script in its own environment, separate from the main project, and it worked perfectly, as can be seen in the video. The charger’s assembly and specifications are in the [Electronic Designed](https://github.com/RoboticsURJC/tfg-amartinez/wiki/Electronic-Design) section.

https://github.com/user-attachments/assets/6d3bf2a0-757a-47d9-b9b2-db871755f1e6

---
Continuing with the interface, I have finished designing the settings for the readings and the data storage system. Pending synchronisation with the mobile app when possible, this is the current status of the section dedicated to configuring medication readings from the ESP32:


https://github.com/user-attachments/assets/3fc3861a-3a5d-4861-a2b4-72746eb05903

---
The next step was to design the button screen displaying today’s doses. On this screen, you can see the doses assigned to the current day and open the drop-down menu to view the dose settings. When synchronised with the mobile phone, if the medicines for that dose have been added, the idea is that they will also be displayed in that drop-down menu. The result is as follows:


https://github.com/user-attachments/assets/d0e3d4b8-b9a8-4dd1-a5ab-aa29ad61d5a8

---

As with the app development section, here are the various videos showing the progress made in data synchronisation—including medication data—and the resulting improvements to the user experience:

* Automatic detection:

https://github.com/user-attachments/assets/ad75a28f-a7be-407b-a182-e3642a43392b

* Sync of medicines v1:

https://github.com/user-attachments/assets/5d215eb5-4dd9-4a15-8988-0d7d079dffcc

* Two-way medicine synchronisation:

https://github.com/user-attachments/assets/facad177-ea15-4f00-bafd-31188713f4b6

* Improving the user experience for medicines:

https://github.com/user-attachments/assets/bac848e8-3537-4fc6-a487-cc0513627540


I have also added the medication data to the figures shown for today:


https://github.com/user-attachments/assets/31305a7a-7ce8-45bd-9e2d-4d998419fab5

---

As with previous updates, a detailed explanation of the changes can be found in the app’s development section. To summarise these updates—which also apply to the ESP—I’ve included here the videos detailing the security-related improvements for both the app and the ESP.

Both the app and the ESP will require a 4-digit PIN to be used and will also feature a token-based authentication system generated by the ESP to prevent any device on the network from modifying the settings or sockets without prior authorisation.

Here are the videos:

* Unique PIN + handling of PIN errors or initial synchronisation:

https://github.com/user-attachments/assets/83f269d6-3724-420c-b032-f720af8b2e25

I then implemented a feature so that the PIN can only be changed in the app, which is why I haven’t included the video here.

* Synchronisation of the app PIN with the ESP + token system:

https://github.com/user-attachments/assets/481bfd5d-c38d-440c-8e63-994e7781e35e

To finalise the PIN synchronisation, I have implemented two-way synchronisation, whereby both devices are kept up to date whenever the PIN is changed on either of them, ensuring it is always the same on both and making it easier for the user. Furthermore, on the ESP, I have implemented a screen timeout, so that if the screen is not touched for, say, one minute, the device locks and switches to the clock screen.

* Two-way PIN synchronisation + ESP timeout:

https://github.com/user-attachments/assets/d603649e-2022-49a9-bab6-8f78ebc47798

----

The next step was to expand the functionality of the ESP Settings; I’ll do the same for the app later on. The features are:
* Show dispenser status
* Change PIN
* Synchronise settings
* Update status
* Restart device
* Factory reset with confirmation

https://github.com/user-attachments/assets/e36b33cd-0a00-47e4-a416-f4e7db95d7db

---

Continuing with the integration of features, I managed to get the MAX30102 heart rate sensor to work by sharing the SCL and SDA pins with the servo. As for the reading history, I will try to implement synchronisation with the app, the storage method and the display at a later stage. For now, the user interface on the ESP is as follows; bear in mind that this is a low-cost sensor and the measurement is an estimate, but I have achieved an error of ±1/2:

https://github.com/user-attachments/assets/359ca499-f27a-4b5f-b7b6-b7a2551a4e97

As you can see in the video, because it is a low-cost sensor, it struggles to detect the first valid heart rate readings before applying the algorithm to them. At the moment, I don’t display any data until there are 10 valid readings, but I could start showing them to the user earlier, even though the ‘good’ readings only start from the 10th one.

I then developed the functionality for storing and displaying the measurement history in the ESP:

https://github.com/user-attachments/assets/6aee81e1-bca5-416d-8f8a-a8bd3d18d50c

## ​🔡​​ **Custom external fonts** ​🔡​

Below, I will outline the step-by-step process I had to follow to obtain the external source files that can be used with LVGL.
### 1️⃣ INSTALL NODE.JS [Linux (Debian / Ubuntu)]
We will use NodeSource, which will install the updated LTS version:
```shell
sudo apt update
sudo apt install -y curl

curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
```

We can then verify that the installation has been successful with these commands. We should see the version of each one if everything is correct:

```shell
node -v
npm -v
```

### 2️⃣ INSTALL (OR RUN) LV_FONT_CONV
The converter can be used without installation using `npx`, or installed globally. It is recommended to use it without installation, but I will show both options.

🔹Option A – Use it with npx (the simplest)
Without installing anything globally:

```shell
npx lv_font_conv -h
```

Or use the version directly from the LVGL repository:
```shell
npx github:lvgl/lv_font_conv -h
```

🔹 Option B – Install it globally
Requires compiling a dependency called canvas on some machines.
```shell
npm install -g lv_font_conv
# or
npm install -g lvgl/lv_font_conv
```

Check:
```shell
lv_font_conv -h
```
⚠️ If you get a canvas-related error on Linux:

Install native dependencies:
```shell
sudo apt install -y build-essential pkg-config libcairo2-dev libjpeg-dev libpango1.0-dev libgif-dev libpng-dev
```

### 3️⃣​ CONVERT A FONT (TTF/OTF → LVGL)
First, we need to obtain the TTF file for the font we want to use. To do this, download the file from this following link [Google Fonts](https://fonts.google.com/)

🔹 Convert a font to LVGL format (.c)
Example of one of the fonts I have created:
- _**Font file**_: /home/ana/Downloads/Montserrat/static/Montserrat-Bold.ttf
- _**Size**_: 46px
- _**Font name**_: montserrat_46_bold
- _**Symbols**_: 0-9 : A-Z a-z áéíóúÁÉÍÓÚñÑ
- _**Final file**_: /home/ana/Documents/TFG/montserrat_46_bold.c
```shell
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
> If you have installed it globally, simply do not specify `npx` before `lv_font_conv`.
This generates the .c file that must be included in the project.

> If you want to generate a BIN font so that the font is loaded at runtime, you must use `--format bin`. This only applies if FS (LittleFS, FATFS, etc.) is used in LVGL, and it would be loaded as follows: `lv_font_t * font = lv_font_load(‘S:/MyFont.bin’);`

### 4️⃣​ INCLUDE THE SOURCE IN YOUR LVGL PROJECT (.c FORMAT)
Once we have the file, we must place it within the project as follows:
`/src/fonts/my_font.c`

In my case, since I use PlatformIO from Visual Studio Code, I must do the following to use the font: 
#### **1.** **`lv_conf.h`**

To use external fonts, you must enable these three options:
```h
/* Enable custom fonts */
#define LV_FONT_CUSTOM 1  

/* Enable loading fonts via C code (.c files generated by lv_font_conv) */
#define LV_FONT_FMT_TXT_LARGE 1

/* (Optional but recommended) Enable UTF-8 text if you use accents and Ñ */
#define LV_TXT_ENC LV_TXT_ENC_UTF8
```
If your project uses LVGL 8.x, you must also have:
```h
#define LV_USE_FONT_FMT_TXT 1
```
IMPORTANT:

> It is NOT necessary to activate any built-in LVGL fonts (they can be set to 0).

> The essential thing is that LV_FONT_CUSTOM and LV_USE_FONT_FMT_TXT are active.

#### **2. Create your own header: `my_font.h`**
It is not mandatory, but it is HIGHLY recommended to have a .h file so that the font can be easily used from anywhere. 

We must place it in: `/include/fonts/my_font.h`

```h
#pragma once
#include <lvgl.h>

#ifdef __cplusplus
extern "C" {
#endif

extern const lv_font_t my_font;

#ifdef __cplusplus
} /* extern "C" */
#endif
```
#### **3. Include the font in the code**
In the file where you use it:
```cpp
#include <lvgl.h>
#include "my_font.h"

void ui_init(void)
{
    lv_obj_t * label = lv_label_create(lv_scr_act());
    lv_obj_set_style_text_font(label, &my_font, LV_PART_MAIN);
    lv_label_set_text(label, "Hello World!");
}
```

With this, LVGL now uses your custom font.

#### **4. Recommended final structure for your project**
```text
/project
 ├── lv_conf.h
 ├── src
 │    ├── main.c
 │    ├── ui.c
 │    └── fonts
 │         └── my_font.c   ← generated by lv_font_conv
 └── include
      └── fonts
           └── my_font.h   ← created by you
```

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
