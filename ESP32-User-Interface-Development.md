This page documents the chronological development of the graphical user interface implemented on the ESP32 dispenser. It describes how the different screens and functionalities evolved until reaching the final version of MyMeds.

---

# Dose Management

After successfully configuring the display and migrating the graphical interface to LVGL, I resumed the development of the MyMeds user interface.

Following the completion of the electronic assembly (see the **Electronic Design** page), I noticed that several interface elements that had previously worked correctly began to fail on the real hardware. Initially, I suspected a hardware-related issue, such as an insufficient power supply, but after several tests I concluded that the problem originated in the software.

The QR code generation and splash screen implementation had to be redesigned, and once these issues were solved I corrected several graphical inconsistencies across the remaining screens.

The first functional module implemented was the **Dose Management** section.

From the home screen, users can access the list of configured medication takes, where they can:

* View existing takes.
* Add new takes.
* Edit existing takes.

Each take can be configured with:

* Scheduled time.
* Repetition mode (every day, weekdays or custom days).
* Reminder activation.
* Advance reminder before the scheduled time.

At this stage the interface was already functional, although some features such as displaying only saved takes, improving the list layout and completing the persistence logic were still pending.

Current progress:

https://github.com/user-attachments/assets/17a57292-8cda-4ad9-bf6f-3fb180cec141

---

# Servo Integration

Before continuing with the graphical interface, I verified the operation of the dispensing mechanism.

The servo was tested independently using a dedicated test program while being powered from its final external power supply instead of the USB connection used during development.

This allowed the complete dispensing mechanism to be validated before integrating it into the main firmware.

The hardware assembly is documented in the **Electronic Design** page.

https://github.com/user-attachments/assets/6d3bf2a0-757a-47d9-b9b2-db871755f1e6

---

## Improved Take Configuration

After completing the initial implementation of the dose management screens, I continued refining both their functionality and their user interface.

The take configuration screen was redesigned to improve usability and prepare it for the future synchronisation with the Android application. In addition to the existing options, the interface now supports selecting the medications associated with each take, making it possible to configure complete medication schedules directly from the dispenser.

At this stage, all information was still managed locally on the ESP32. Synchronisation with the mobile application would be implemented later, allowing both devices to share the same medication database and scheduled takes.

The updated interface is shown below.

https://github.com/user-attachments/assets/3fc3861a-3a5d-4861-a2b4-72746eb05903


---

# Today's Takes

Then I implemented the **Today's Takes** screen.

This interface displays all medication takes scheduled for the current day and allows the user to expand each take to view its associated information.

After synchronisation with the mobile application was implemented, this screen also displayed the medications associated with each take.

Current implementation:

https://github.com/user-attachments/assets/d0e3d4b8-b9a8-4dd1-a5ab-aa29ad61d5a8

---

# Data Synchronisation

Once the graphical interface was functional, the next milestone was synchronising the ESP32 with the Android application.

The complete implementation is documented in the **App Development** page. Below are the main development milestones.

## Automatic device detection

https://github.com/user-attachments/assets/ad75a28f-a7be-407b-a182-e3642a43392b

## First medicine synchronisation

https://github.com/user-attachments/assets/5d215eb5-4dd9-4a15-8988-0d7d079dffcc

## Two-way synchronisation

https://github.com/user-attachments/assets/facad177-ea15-4f00-bafd-31188713f4b6

## User experience improvements

https://github.com/user-attachments/assets/bac848e8-3537-4fc6-a487-cc0513627540

After these improvements, the medication information was also integrated into the **Today's Takes** screen.

https://github.com/user-attachments/assets/31305a7a-7ce8-45bd-9e2d-4d998419fab5

---

# Security

The next functionality implemented was the security system.

As explained in the **App Development** page, both the Android application and the dispenser use:

* A shared 4-digit PIN.
* Token-based authentication.
* Bidirectional PIN synchronisation.

The following videos illustrate the different development stages.

## PIN authentication

https://github.com/user-attachments/assets/83f269d6-3724-420c-b032-f720af8b2e25

## PIN synchronisation and token authentication

https://github.com/user-attachments/assets/481bfd5d-c38d-440c-8e63-994e7781e35e

## Bidirectional PIN synchronisation and screen timeout

The final version also introduced an automatic screen timeout that locks the dispenser after a period of inactivity.

https://github.com/user-attachments/assets/d603649e-2022-49a9-bab6-8f78ebc47798

---

# Settings

Once the synchronisation and security mechanisms were completed, I expanded the functionality of the **Settings** screen.

The final version includes:

* Device status.
* Change PIN.
* Synchronise settings.
* Refresh status.
* Restart device.
* Factory reset with confirmation.

Current implementation:

https://github.com/user-attachments/assets/e36b33cd-0a00-47e4-a416-f4e7db95d7db

---

# Pulse Sensor

The final subsystem integrated into the ESP32 interface was the MAX30102 heart rate sensor.

The sensor shares the I²C bus with the servo controller and provides an estimate of the user's heart rate.

Although it is a low-cost sensor, after calibration the measurement error was reduced to approximately **±1–2 BPM** under normal operating conditions.

Initially the interface only displayed measurements after collecting ten valid samples, since the first readings are usually unstable while the internal algorithm converges.

Current implementation:

https://github.com/user-attachments/assets/359ca499-f27a-4b5f-b7b6-b7a2551a4e97

---

# Pulse History

The final improvement consisted of storing the measurements locally and displaying the complete history directly on the dispenser.

Current implementation:

https://github.com/user-attachments/assets/6aee81e1-bca5-416d-8f8a-a8bd3d18d50c
