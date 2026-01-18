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



