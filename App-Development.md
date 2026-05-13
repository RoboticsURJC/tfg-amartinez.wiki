The development of the mobile application will be for Android devices because it is easier to develop than IOS applications.

To develop the app, I am going to use the Android Studio application. It is the official integrated development environment for the Android platform, so there is plenty of documentation and projects available to develop the project's application without ever having done one before. 

Since I don't know how to develop applications, I am using a basic template from the application itself as the basis for the project and modifying it from there. So far, I have displayed the MyMeds logo when starting the application and created the home screen where the buttons for the different options are displayed. The options are not yet final, but I chose these to get an idea. 

Below is a video showing the device simulated by the application with what I have so far.

https://github.com/user-attachments/assets/132e5f03-8253-4989-8bbc-b355913a2cb1

Since I have to finish soldering components in order to continue using the ESP32, the next step I took in developing the app was to simulate the QR scanner for the board's Wi-Fi connection. The structure of the simulation will make it direct and easy to scan when I move on to the real scan, without having to get stuck now in the development of the mobile application. With this progress, the application is in this phase:

https://github.com/user-attachments/assets/affa2861-cf50-4997-9b16-a0ec65c78e8c

---
Before continuing, I decided to test what I had on a physical device using an Android mobile phone I had. When I ran it, I saw that the application did not behave the same way on the simulator as it did on the mobile phone because the simulator allows errors and actions that Android does not actually allow. 

After resolving these issues, which were based on the design of the logo I had and a structural error in the tablet configuration fragment, the result once it was functional was as follows:


https://github.com/user-attachments/assets/da9a6249-aae3-447a-b697-adfc8371dd8a


From that moment on, I decided to test everything I developed on my mobile device to avoid future problems and wasted time.

Continuing with the development of the pillbox configuration, I started with the first screen dedicated to configuring pill doses. To do this, I took into account the options available when configuring a dose, such as the time, the medicines, the days they are taken, and whether reminders and/or advance notifications are activated.

As it is currently simulated, I created it with a simple fragment in which I simulate a dose that later, when it is real, will only need to be subtly adapted to use the actual data. It also has options to delete the dose, edit it, and add a new one. As you will see below, the deletion of doses is already implemented as it is part of the fragment itself, whereas editing or adding doses will be the next steps. I have implemented a status to identify whether or not there are doses configured and, depending on that status, the layout of the aforementioned list of doses is displayed, or else the layout indicating that there are no doses and allowing one to be added.

https://github.com/user-attachments/assets/5b0fabb3-44ff-487e-a35f-9556f40f5ff7

The next step would be the screen where you configure or edit a dose. This screen shows the time, days of the week, medications for the dose and quantity, activation of the reminder for the dose, and the possibility of a pre-reminder alert, which can be set for 5, 10, 15, 20, and 30 minutes before the reminder.

In addition, I have applied restrictions so that the dose cannot be saved without at least one time, one day, and one medication with its quantity being specified. 

For now, it is still simulated, but the next step I will take is to allow more than one medication per dose and create a Take data model so that doses can be saved, even if not yet in real time. This will make it easier to adapt later. The result of this latest update is as follows:

https://github.com/user-attachments/assets/99d8c1d5-9ef7-48ae-aff6-25b1a5716286

In addition to implementing changes to allow for more than one medicine, I have also created data models to facilitate future saving. These models are Medicine, Take, and DayOfWeek, as well as a layout just for medicines. The result is as follows:

https://github.com/user-attachments/assets/d3686501-f45a-492a-83cb-589acbf36dfc

---

The following updates focus on synchronising the app and the ESP. First, I ensured that the app and the ESP could connect efficiently and in a user-friendly manner. I also made sure that the app would automatically detect whether the ESP was connected or not, even after the app’s data had been cleared or the ESP had been restarted.


https://github.com/user-attachments/assets/fbf8aa76-ad0e-4d65-a6ff-4f692c270648

The next step was to synchronise data from both systems and add a medication option to the ESP’s dosing settings. To make this easier, I created a repository for adding medications within the app, in the ‘Medications’ section on the home screen. This way, the app automatically sends the medications, along with the scheduled doses, to the ESP and vice versa. The aim of all this is so that if either system encounters problems and loses data, the other can serve as a backup. This is the first version, where I haven’t yet improved the UX, and the medications only synchronised if you first went into the dosing settings:


https://github.com/user-attachments/assets/402c18c0-6ee3-4d60-87eb-2c69a2d4d48a


The next version already includes the fixes for UX and synchronisation, meaning that all data is now sent and received as soon as the app is opened. First, here is a video showing the fixed two-way synchronisation, followed by the video of the final UX:


https://github.com/user-attachments/assets/910ee094-eb81-45a9-9171-a720f3361436


https://github.com/user-attachments/assets/1ee89c9a-b91d-4830-87cf-ea3a44e6ecf3

---

Finally, I’ve added the option to view today’s takes in the app, just as you can on the ESP, and I’ve also included information on what the next take of the day is:

https://github.com/user-attachments/assets/48265419-989a-4916-89fe-9a8877d638ae






