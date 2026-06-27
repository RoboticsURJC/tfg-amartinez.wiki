This page documents the migration of the MyMeds graphical interface to **LVGL (Light and Versatile Graphics Library)**. It describes why the library was chosen, the migration from Arduino IDE to PlatformIO, the configuration process, the problems encountered during development, and the solutions adopted.

---

# Why LVGL?

The first graphical prototypes of MyMeds were developed using the graphics capabilities provided by **TFT_eSPI**. Although this library is suitable for simple interfaces, it quickly became insufficient as the project evolved and required multiple screens, reusable widgets, event handling and more advanced graphics.

For this reason, I decided to migrate the graphical interface to **LVGL**, an open-source graphics framework specifically designed for embedded systems.

Some of the features that motivated this decision were:

- Multiple screens and navigation.
- Reusable widgets.
- Event-driven programming.
- Styles and themes.
- Better touchscreen integration.
- Cleaner and more modular code.

---

# Migration from Arduino IDE to PlatformIO

The first experiments with LVGL were carried out using Arduino IDE.

However, LVGL significantly increased the size and complexity of the project. As the number of libraries and source files grew, Arduino IDE became difficult to manage and frequently ran into compilation and memory-related issues.

To overcome these limitations, I migrated the project to **PlatformIO** running inside **Visual Studio Code**.

PlatformIO offered several advantages:

- Better dependency management.
- Automatic library installation.
- Improved project organisation.
- Easier maintenance.
- Better scalability for large embedded projects.

The final version of MyMeds was entirely developed using PlatformIO.

---

# First LVGL Tests

After migrating to LVGL, the first objective was simply displaying a text label centred on the screen.

Initially, the display configuration was incorrect and several graphical problems appeared.

<img width="1200" height="396" alt="fallos_pantalla" src="https://github.com/user-attachments/assets/3cfd4474-893b-434d-9061-2de9a19f3778" />

To solve these problems I experimented with different display parameters, including:

- Screen rotation.
- Display offsets.
- RGB/BGR colour order.
- Colour inversion.
- Driver configuration.

After several iterations, the display was finally configured correctly and the first successful LVGL application displayed the classic **"Hello World!"** message.

<img width="1200" height="396" alt="hello_world" src="https://github.com/user-attachments/assets/59bdaedb-28c9-4dd8-9ace-1b4e0561b9b5" />

---

# Touchscreen Calibration

Once the display was working correctly, the next step was configuring the touchscreen.

To simplify the calibration process, I developed a small program that printed the raw touch coordinates through the serial monitor.

Initially, the touchscreen was not detected correctly because of configuration problems within the driver. After correcting these issues, I recorded the RAW values obtained when touching each corner of the display and mapped them to screen coordinates.

The final calibration values were:

```cpp
#define RAW_X_MIN 130
#define RAW_X_MAX 3710
#define RAW_Y_MIN 250
#define RAW_Y_MAX 3840
```

These values produced accurate touch detection across the entire display.

---

# LVGL 9 vs LVGL 8

The first versions of MyMeds were developed using **LVGL 9.4.0**.

Although the library worked correctly, it presented an important limitation for this project: **custom external fonts**.

The largest built-in font available was not large enough to display important information such as the current time in a way that could easily be read from a distance.

At this stage the interface already included:

- Splash screen.
- Home screen.
- Clock.
- Navigation button.

https://github.com/user-attachments/assets/b726911e-a5d2-42e7-a987-e4cde5cea281

I wanted to use larger custom fonts generated from TrueType (.ttf) files. However, after several attempts I discovered that the available font conversion tools only generated files compatible with **LVGL 8**, not with LVGL 9.

After trying different alternatives, I finally decided to migrate the project to **LVGL 8.4.0**, which allowed external fonts to be integrated successfully.

The complete procedure for generating these fonts is documented separately in the **LVGL Custom Fonts** page.

---

# Code Modularisation

Once the graphical interface and the external fonts were working correctly, I reorganised the project into independent modules.

Instead of concentrating the entire graphical interface in a single source file, the project was divided into modules responsible for different parts of the system, including:

- Home screen.
- Clock.
- Wi-Fi management.
- Settings.
- Medication takes.
- Pulse sensor.

This modular structure considerably improved the readability and maintainability of the project while simplifying the implementation of new features.

The state of the project after this reorganisation is shown below.

https://github.com/user-attachments/assets/0b944f96-4de3-45fb-aa7b-575f5b7ca1ca

---

# Related Pages

The following Wiki pages provide additional information related to the graphical interface:

- **[ESP32-2432S028R Display and Touchscreen Setup](https://github.com/RoboticsURJC/tfg-amartinez/wiki/ESP32%E2%80%902432S028R-Display-and-Touchscreen-Setup)**
- **[LVGL Custom Fonts](https://github.com/RoboticsURJC/tfg-amartinez/wiki/LVGL-Custom-Fonts)**
- **[ESP32 User Interface Development](https://github.com/RoboticsURJC/tfg-amartinez/wiki/Board-Interface-Development)**