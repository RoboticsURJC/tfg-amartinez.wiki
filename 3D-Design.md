The 3D design of the project is based on the design of the repository mentioned in the initial information search section.

For the development of the design I have used the 3D design application Shapr3D.

First of all, I have designed the part of the device where the touch screen is installed for the user. In order to be able to use the ESP-32's own memory card, I have modified the original design so that it extends out of the device and the card can be manipulated through a slot at the top of the screen. The designed piece would be as follows:

![Screenshot from 2025-02-26 19-54-22](https://github.com/user-attachments/assets/e8b00d21-b458-4bd9-a23a-23dbcf7fed2c)


[3D visuals - Screen holder](https://skfb.ly/pu7RN)

The idea behind this design is that it should have, in addition to an accessible slot, an inclination of the screen for ease of use and viewing. The rest of the structure will be added to this piece in the design, which will also be modified and adapted to the user's needs and to the dimensions of the prints available for our printer model. The latter is due to the size limits of the printing beds of the printer I have available for the development of the TFG.

I am continuing with the 3D design of the pill box, based on a circular design, which I think is the most appropriate as the beds where the pills are placed will have a rotational movement. I have added the recess with a ramp that I need to add and a flat area at the end so that the pills can be dispensed when it is time to take them. The result is as follows:

![WhatsApp Image 2026-01-07 at 18 28 25](https://github.com/user-attachments/assets/36002e88-f048-451d-9cb6-41e025534791)

[3D visuals - Pillbox base (Phase 1)](https://sketchfab.com/3d-models/base-fase1-pastillero-4b3922de46e74ae49eba9cfbe1670500)

The next thing I will do is take measurements of the base PCB to design its mounting, as well as the area where the USB-C connector was located to power the device.

I continued with the design of the pillbox base, adding the mount for the base PCB, the USB-C connector, speaker grilles, and a recess for the pulse and oxygenation sensor if there was time, as well as brackets to attach the base lid, which will later be joined to the first layer of pills. El diseño es el siguiente:

<img width="1236" height="1015" alt="Screenshot from 2026-03-14 12-22-56" src="https://github.com/user-attachments/assets/be820e70-d947-44d2-8e86-d0f3033635d1" />

[3D visuals - Pillbox base (Phase 2)](https://skfb.ly/pHzVs)

I finally printed it; here is the printing process and how the printed part turned out. I need to make some adjustments so that the PCB fits better, as the solder pins are sticking out, but the part is otherwise fine.


![Impresion_base_final](https://github.com/user-attachments/assets/6ace04e4-9c49-4b04-bdda-a3152d3f3523)

The next thing I designed was the lid for the base of the pill dispenser, which will serve as the base and connect to the rotating pill trays. The design is as follows:

<img width="984" height="918" alt="Captura de pantalla 2026-03-23 121638" src="https://github.com/user-attachments/assets/9ff10cf7-689c-474a-9d27-ce96ef67c3e2" />

[3D visuals - Pillbox base lid](https://skfb.ly/pHN7v)

Once the part has been printed, this is what it looks like when assembled:

![Impresion_tapa_base](https://github.com/user-attachments/assets/94694b71-1af6-418a-bc48-003e75204065)

---

The next steps in the design of the components would be the pill tray and the possible dispensing mechanisms. For the time being, I have designed the pill tray to use a spring-loaded ratchet mechanism and a small brake/lock to ensure that it moves one position with each push. The two components are as follows:

* Pill tray:

<img width="1648" height="886" alt="Captura de pantalla 2026-05-13 130926" src="https://github.com/user-attachments/assets/0a579e9d-c6d1-41a1-a125-fdc0f80eae53" />

<img width="2048" height="900" alt="cama_pastillero_trinquete" src="https://github.com/user-attachments/assets/867ccc56-8e2f-4733-a0e1-40f5ac94bae7" />

[3D visuals - Pillbox tray ratchet ](https://skfb.ly/pJX8s)

* Spring-loaded ratchet mechanism:

<img width="2048" height="1152" alt="Trinquete_mecanismo" src="https://github.com/user-attachments/assets/6b6d916e-9156-41fa-9006-44217375a7e4" />

The ratchet mechanism is from the repository I used as inspiration; you can find it at the following link:
[Spring-loaded ratchet mechanism](https://makerworld.com/es/models/389626-automatic-pill-dispenser#profileId-290681)

---

The next design was that of the pill-shaped bed base, on which the circular bed rests and which houses the servo and the mechanism that moves the bed:

<img width="1502" height="700" alt="Captura de pantalla 2026-05-25 200527" src="https://github.com/user-attachments/assets/9bc8d4db-12ee-4c4a-bc86-ac2e0913cec1" />

<img width="1600" height="700" alt="WhatsApp Image 2026-05-25 at 20 08 30" src="https://github.com/user-attachments/assets/be9a9a12-8494-409c-8195-bb263234fd90" />

[3D visuals - Base bed pills ](https://skfb.ly/pKw7X)

---

I have also designed the dispenser cover with the device name in 3D and the new sprocket, as the previous one was too short:

* Pill box lid:

<img width="1476" height="544" alt="Captura de pantalla 2026-05-25 201143" src="https://github.com/user-attachments/assets/e23f9289-1548-4f4d-afdb-145b70feaab6" />

<img width="1152" height="2048" alt="WhatsApp Image 2026-05-22 at 19 19 32" src="https://github.com/user-attachments/assets/41cdf8b5-b19c-4df4-97b0-712fe129b162" />

[3D visuals - Pill box lid ](https://skfb.ly/pKwpU)


* Longer sprocket:

<img width="1281" height="430" alt="Captura de pantalla 2026-05-25 201257" src="https://github.com/user-attachments/assets/b5a99787-219b-47e4-8a68-22df96a414b7" />

[3D visuals - Longer sprocket ](https://skfb.ly/pKwpS)

After several sprocket designs, resulting from minor adjustments, the final functional design used to ensure the dispensing mechanism worked correctly was this:

<img width="641" height="226" alt="Piñón_final" src="https://github.com/user-attachments/assets/4e4c7b36-3b49-4548-9b4b-8e134bf23579" />

[3D visuals - Final sprocket ](https://skfb.ly/pLrNw)

---

Also, to allow for positional adjustments, I had to design a hub to change the position of the ratchet spring:

<img width="633" height="293" alt="Bloque_mod_muelle_trinquete" src="https://github.com/user-attachments/assets/2d6d0879-eb44-4dc0-bd0d-b52cc951c873" />

[3D visuals - Mod Spring Block](https://skfb.ly/pLrMR)

---

For the screen mount, I’ve used the design from the repository that I used as a reference, as it worked well with my pillbox design. It can be found at the following link: [Screen mount](https://makerworld.com/es/models/389626-automatic-pill-dispenser#profileId-290681)

<img width="1600" height="1071" alt="Soporte_pantalla" src="https://github.com/user-attachments/assets/9684f833-f09f-4164-8b32-809bdafc095b" />

---

Then, to make it easier to collect the tablets, I designed a ‘cup’ into which the tablets fall and can be easily collected:

<img width="896" height="360" alt="Taza_pastillas" src="https://github.com/user-attachments/assets/4e00d46b-241b-4492-b429-24e8a605c031" />

<img width="1600" height="700" alt="Taza_pastillas" src="https://github.com/user-attachments/assets/9ba97896-6c5b-4f7d-87df-6ab91b88439d" />

[3D visuals - Pills cup](https://skfb.ly/pLrMX)