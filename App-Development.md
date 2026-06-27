The development of the mobile application will be for Android devices because it is easier to develop than IOS applications.

To develop the app, I am going to use the Android Studio application. It is the official integrated development environment for the Android platform, so there is plenty of documentation and projects available to develop the project's application without ever having done one before. 

## Initial Application

Since I don't know how to develop applications, I am using a basic template from the application itself as the basis for the project and modifying it from there. So far, I have displayed the MyMeds logo when starting the application and created the home screen where the buttons for the different options are displayed. The options are not yet final, but I chose these to get an idea. 

Below is a video showing the device simulated by the application with what I have so far.

https://github.com/user-attachments/assets/132e5f03-8253-4989-8bbc-b355913a2cb1

Since I have to finish soldering components in order to continue using the ESP32, the next step I took in developing the app was to simulate the QR scanner for the board's Wi-Fi connection. The structure of the simulation will make it direct and easy to scan when I move on to the real scan, without having to get stuck now in the development of the mobile application. With this progress, the application is in this phase:

https://github.com/user-attachments/assets/affa2861-cf50-4997-9b16-a0ec65c78e8c

---

## Testing on a Physical Device
Before continuing, I decided to test what I had on a physical device using an Android mobile phone I had. When I ran it, I saw that the application did not behave the same way on the simulator as it did on the mobile phone because the simulator allows errors and actions that Android does not actually allow. 

After resolving these issues, which were based on the design of the logo I had and a structural error in the tablet configuration fragment, the result once it was functional was as follows:


https://github.com/user-attachments/assets/da9a6249-aae3-447a-b697-adfc8371dd8a


From that moment on, I decided to test everything I developed on my mobile device to avoid future problems and wasted time.

## Take Management

Continuing with the development of the pillbox configuration, I started with the first screen dedicated to configuring pill doses. To do this, I took into account the options available when configuring a dose, such as the time, the medicines, the days they are taken, and whether reminders and/or advance notifications are activated.

### Take List

As it is currently simulated, I created it with a simple fragment in which I simulate a dose that later, when it is real, will only need to be subtly adapted to use the actual data. It also has options to delete the dose, edit it, and add a new one. As you will see below, the deletion of doses is already implemented as it is part of the fragment itself, whereas editing or adding doses will be the next steps. I have implemented a status to identify whether or not there are doses configured and, depending on that status, the layout of the aforementioned list of doses is displayed, or else the layout indicating that there are no doses and allowing one to be added.

https://github.com/user-attachments/assets/5b0fabb3-44ff-487e-a35f-9556f40f5ff7

### Take Editor

The next step would be the screen where you configure or edit a dose. This screen shows the time, days of the week, medications for the dose and quantity, activation of the reminder for the dose, and the possibility of a pre-reminder alert, which can be set for 5, 10, 15, 20, and 30 minutes before the reminder.

In addition, I have applied restrictions so that the dose cannot be saved without at least one time, one day, and one medication with its quantity being specified. 

For now, it is still simulated, but the next step I will take is to allow more than one medication per dose and create a Take data model so that doses can be saved, even if not yet in real time. This will make it easier to adapt later. The result of this latest update is as follows:

https://github.com/user-attachments/assets/99d8c1d5-9ef7-48ae-aff6-25b1a5716286

### Data Models

In addition to implementing changes to allow for more than one medicine, I have also created data models to facilitate future saving. These models are Medicine, Take, and DayOfWeek, as well as a layout just for medicines. The result is as follows:

https://github.com/user-attachments/assets/d3686501-f45a-492a-83cb-589acbf36dfc

---
## ESP32 Synchronisation
### Automatic Device Detection

The following updates focus on synchronising the app and the ESP. First, I ensured that the app and the ESP could connect efficiently and in a user-friendly manner. I also made sure that the app would automatically detect whether the ESP was connected or not, even after the app’s data had been cleared or the ESP had been restarted.


https://github.com/user-attachments/assets/fbf8aa76-ad0e-4d65-a6ff-4f692c270648

### Medicines Synchronisation

The next step was to synchronise data from both systems and add a medication option to the ESP’s dosing settings. To make this easier, I created a repository for adding medications within the app, in the ‘Medications’ section on the home screen. This way, the app automatically sends the medications, along with the scheduled doses, to the ESP and vice versa. The aim of all this is so that if either system encounters problems and loses data, the other can serve as a backup. This is the first version, where I haven’t yet improved the UX, and the medications only synchronised if you first went into the dosing settings:


https://github.com/user-attachments/assets/402c18c0-6ee3-4d60-87eb-2c69a2d4d48a

### UX Improvements

The next version already includes the fixes for UX and synchronisation, meaning that all data is now sent and received as soon as the app is opened. First, here is a video showing the fixed two-way synchronisation, followed by the video of the final UX:


https://github.com/user-attachments/assets/910ee094-eb81-45a9-9171-a720f3361436


https://github.com/user-attachments/assets/1ee89c9a-b91d-4830-87cf-ea3a44e6ecf3

---

## Today's Takes

Finally, I’ve added the option to view today’s takes in the app, just as you can on the ESP, and I’ve also included information on what the next take of the day is:

https://github.com/user-attachments/assets/48265419-989a-4916-89fe-9a8877d638ae


---

## Security
### PIN Authentication

The next step was to add security measures for using both the app and the ESP. I thought the easiest option, and the one best suited to the device’s users, would be to use a 4-digit PIN. 

By default, the PIN for both the app and the ESP is 1234. 

First, I implemented a simple mechanism that only allows the use of that PIN, permits multiple attempts, and displays an ‘incorrect PIN’ message when entered incorrectly. I also took the opportunity to show in the video that, should synchronisation between the app and the ESP fail, resending the credentials should re-establish the connection. These failures can occur because the speed at which the ESP establishes connections and the speed of the WiFi itself are slower than the app, meaning the app does not have time to receive the first synchronisation request and respond.

The following video demonstrates what has been discussed regarding this first version:

https://github.com/user-attachments/assets/50734e63-5491-4401-a26f-936a59e50fef

I then added the option to change the app’s PIN, including a settings button with the option to change the PIN. The generic PIN for the ESP is still included in this version. In the video, we can see how this new feature would work in the app:

https://github.com/user-attachments/assets/709fc0c6-e886-44fd-b5ca-2670d6a99f2e

### PIN Synchronisation and Token Authentication

The next change I made to improve security was to synchronise the sending of the app’s PIN to the ESP when the app is unlocked, to keep the ESP up to date in the event of a power cut or reboot. This way, both share the same PIN, thereby also avoiding the need to remember two different PINs.

In addition, I also implemented a token-based authentication system. The app and the dispenser are linked via a unique token generated by the ESP32. All subsequent requests include this token in an HTTP header. The dispenser compares the received token with the one stored internally and only processes the request if they match. This prevents any device on the network from modifying the settings or the taps without prior authorisation.

You can see this new version of the security system in the video below:

https://github.com/user-attachments/assets/0a7c6a81-ad2b-4321-a431-b59adfd067dd

To finalise the PIN synchronisation, I have implemented two-way synchronisation, whereby both devices are kept up to date whenever the PIN is changed on either of them, ensuring that it is always the same on both and making it easier for the user.

https://github.com/user-attachments/assets/069a16df-c60d-41d7-9949-ea8ceaf5c472

---

## Pulse History

The next step was to develop the display of the measurement history received by the ESP app, allowing the last 20 measurements to be viewed in a list, all of them to be displayed in a graph, and a PDF to be generated containing all the data. It is also possible to filter by date:

https://github.com/user-attachments/assets/fa29cd5d-9cd1-4d5d-802c-da71a8842ff5



