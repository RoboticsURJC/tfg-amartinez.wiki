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
