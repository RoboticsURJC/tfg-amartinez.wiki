To begin with the hardware development, I decided to use the design I found in the repository I am using as a basis. This is the [PCB Base assembly](https://github.com/Shaztech/Pilldispenser/blob/main/Guides/1%20-%20PCB%20Assembly.pdf) you can see in that reposetory.

The main thing was to make the PCB that will control the motors that move the pill box beds. This PCB design was made without including the components on the board, so I requested the blank board to take care of soldering the components myself. This is the PCB in question:


![PCB_vacia](https://github.com/user-attachments/assets/71e8b4d9-fee5-41de-b819-c633ba6026b2)


Because it is a small board, it involves microelectronic components, which require specific soldering tools or very advanced experience to do with basic equipment. After consulting with the university's laboratory department about soldering equipment with tin paste and a heat gun, they told me that they only had a normal tin soldering iron, which, without experience, could ruin the board and solder poorly.

Finally, I had to ask for help at the place where I was doing my internship so that they could solder it for me with their more professional equipment. I had some of the components, and others were provided to me there, as some of mine were too large for that board. The result once soldered was as follows:


![PCB_alante](https://github.com/user-attachments/assets/c5eaf508-3752-4ac5-b0c0-fdca668116de)

![PCB_atras](https://github.com/user-attachments/assets/0171f717-9694-4d52-b295-29558916dd6d)

---
For my part, I tried to solder other components I needed with the normal soldering iron, such as the USB-C connector with its wiring to then try to solder it to the aforementioned PCB. This was the first result I obtained after a few attempts in which I accidentally joined some solder due to the tiny space and short circuit. As a first attempt, it's not bad, but I'll have to improve it to achieve a more reliable final result.


<img width="996" height="772" alt="USB-C_connector_diagram" src="https://github.com/user-attachments/assets/c29117e8-e9a8-4553-8404-3100269c9c12" />

![USB_C_1](https://github.com/user-attachments/assets/b718f7b2-1f24-4924-81a1-3fb975828065)

---

Continuing with the hardware development, I proceeded to solder the PCB that serves as a connection between the different beds of the pill dispenser. Since I only have male headers, I soldered those to the PCB for the time being. I don't have much experience soldering but I started by applying tin to the PCB connectors. 

![Conector_pcb_sin](https://github.com/user-attachments/assets/ef2c45da-bfa3-4702-a3ae-432f5a35e260)

I made my first attempt without tinning the headers pins, and it went wrong because the connections didn't work when I checked them with the multimeter:
![Conector_pcb_mal](https://github.com/user-attachments/assets/34634b9e-6d03-48e3-bcd5-f378e901f0ca)


Then I tried again, this time soldering the pins as well, and I got the following functional result:
![Conector_pcb_bien](https://github.com/user-attachments/assets/f66bcea1-3d28-44b0-85ba-4445db3f0674)


I still need to solder the motor and the female headers to the PCB output, but for now I've achieved quite a lot. I have managed to solder the motor to the connection PCB. At the moment I don't have the female header, but I will solder it when I get it. This is what I have right now:

![PCB-motor](https://github.com/user-attachments/assets/23dbfb0c-798c-42ae-8131-c75f5e7390a1)



![PCB-motor2](https://github.com/user-attachments/assets/d13ecafc-b24e-4922-8929-5daa91402a0d)

To start with the complex parts, I soldered the necessary cables to the base PCB. I decided to use female Dupont cables so that the board can be connected and disconnected as desired, giving it greater versatility and reusability. First, I soldered the cables connected to the ESP32, starting with those for the LCD kit (GND, SDA, SCL, +3.3V):

![PCB_cables_LCD1](https://github.com/user-attachments/assets/96ec4c2b-21b5-4dde-8d75-a6a893e7ccd3)

![PCB_cables_LCD2](https://github.com/user-attachments/assets/09e890d8-a742-44a5-9f3f-a132deafc9d0)

Then I soldered the D+, D- and +5V(IN) cables from the USB-C connector through the base PCB:
![PCB_cables_LCD3](https://github.com/user-attachments/assets/10a3239a-1622-40ce-9952-30f5ac7da64e)

---
After many failed attempts due to the millimetric soldering, I managed to solder the cables that connect the ESP32 to the project's base PCB. These are very delicate solder joints that I will have to protect with hot silicone so that they do not break later on. I have opted to use female Dupont cables so that I can easily connect the PCB and use it for other things. The result was as follows:


![WhatsApp Image 2026-01-06 at 13 38 50](https://github.com/user-attachments/assets/79eeb935-1d88-482c-9791-d1d3dab7fe8b)


Because I soldered wires to the board, the screen is not working properly now, as power is being diverted to those wires. 
I hope that once I have soldered all the basics between the two boards and the power is coming in externally from the USB-C, this problem will be solved, as I cannot continue with the board right now because it needs more power to generate the QR code it uses to connect to Wi-Fi.

Finally, I soldered the USB to the base PCB to see if that would solve the problem. As for the USB-C, I decided to get one that already came with cables because the one I made initially broke at the slightest touch. The soldering turned out like this:

![PCB_cables_USB-C](https://github.com/user-attachments/assets/8d28f729-27e7-4464-b0f0-56bd58b8a7d6)

![PCB_cables_USB-C_2](https://github.com/user-attachments/assets/9425d655-2d01-4518-a4cc-ee6df98a0163)

![ESP32_con_PCB](https://github.com/user-attachments/assets/97b22224-b6c7-42f3-a2f0-2dc58f2bc6af)

Despite having soldered everything, unfortunately, the problem was not solved, and we must find out what the problem is or if something was damaged when soldering the cables to the ESP32.

https://github.com/user-attachments/assets/f88b91b5-c320-436a-929f-b173c4a44404

I finally managed to sort out the problem after soldering the wires, as it turned out to be a coding issue rather than an electronic fault.

---
I then put everything together with the servo to check that the voltages were coming through properly and that everything was working correctly. The image below shows the assembly, and you can see it in action in the [Board Interface Development](https://github.com/RoboticsURJC/tfg-amartinez/wiki/Board-Interface-Development) section.

![ESP32_montaje_motor](https://github.com/user-attachments/assets/295e1826-d195-4928-a07c-943e1ed191ae)

To power it, I use a USB-C charger with a 5V, 3A output. The specifications of this particular charger are as follows: 

![cargador](https://github.com/user-attachments/assets/c7570d70-d17f-4d9a-a676-f54004db1e00)

---
To add the functionality of measuring heart rate and blood oxygen levels, I have prepared a MAX30102 sensor with the relevant pins, which we will then connect to the circuit board using a mini breadboard. Here is the sensor:

![collage_sensor](https://github.com/user-attachments/assets/b3c039af-ff90-46a3-983b-5f1fb7629c51)

Given that the sensor also uses SDA and SCL for communication, the solution I have adopted is to use a breadboard to make the connections in parallel with those on the main PCB. In this way, the ESP32 can communicate with both the servo and the sensor via their SDA and SCL connections, and both receive the necessary power directly through the PCB, which is connected to the 5V USB-C charging port.

To this end, I have created a simple visual representation in Fritzing of how the connections would look:

<img width="1301" height="801" alt="Screenshot from 2026-04-11 19-33-43" src="https://github.com/user-attachments/assets/f9ad647f-b4fa-43dc-85c6-2689c3b56329" />

---

As the cables soldered to the ESP have solder joints that can break easily, after this happened to one of the cables, I decided to use hot silicone to protect the solder joints and secure the cables to the ESP. This prevents the solder joints from being subjected to bending and twisting, thus stopping them from breaking:

<img width="2048" height="650" alt="solucion_silicona_soldaduras" src="https://github.com/user-attachments/assets/1dce0366-08a5-4c6d-a99e-c542389fac86" />
