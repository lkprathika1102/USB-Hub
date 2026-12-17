---
title: "USB-Hub"
github: "https://github.com/lkprathika1102/USB-Hub"
description: "A custom 4-port USB 2.0 hub PCB built with the Microchip USB2514B , USB-C upstream input and onboard 3.3V regulation"
created_at: "2026-12-13"
---

# December 13: Designing and verifying the 4 Port Schematic in KiCad
Today I installed iCad for the first time, and got started with my first project where I selected all the components after a lot of research and finally completed the full schematic of my custom 4 port USB 2.0 Hub which was build around the USB2415B_Bi controller,
The whole UI and the lots of components are a bit overwhelming for me currntly and I think I am slowly getting a hang of it
I started by setting up the USB C Receptacle with dual 5.1k resistors on CC1 and CC2 so that the host device negotiate the power properly.
bu then to provide a stable power supply for the chip I wired the AMS1117 regulator with 10uF bulk capacitors and also 100nF decoupling capacitors
next I worked on the USB2514B's configuration which included adding the voltage divider, resistors, filter and load capacitors and also a 24MHz Crystal

Once This part was done I quickly completed the connection of the net 4 USB ports using their net labels for their respective D+ and D- signs

During the process, I realised that I had messed up my crystal connection so I fixed that also, the first time I ran the Electrical Rules Checker(ECR) it showed some power related issues so I added PWR_Flag symbols to rectify the errors

finalyy when I ran the ECR once again, finally it executed suceeesly with 0 errors and just 2 warning, which I am not sure what they are
Thus with the scematics thus completed I plan to move to the next step

**Total time spent: 3h**

<img width="659" height="434" alt="Screen Shot 2026-12-14 at 01 43 53 AM" src="https://github.com/user-attachments/assets/d12a9365-acb1-4a3c-8387-2bcacebf314c" />
<img width="1538" height="836" alt="Screen Shot 2026-12-14 at 01 41 30 AM" src="https://github.com/user-attachments/assets/3b903f5e-0e24-47d2-ac7c-5c6d1eeaa411" />
<img width="1106" height="808" alt="Screen Shot 2026-12-14 at 01 16 21 AM" src="https://github.com/user-attachments/assets/322b0a59-1afb-4489-89a3-c21ac0083e96" />
<img width="1376" height="808" alt="Screen Shot 2026-12-14 at 01 10 02 AM" src="https://github.com/user-attachments/assets/6ab6fb2d-65cd-475f-a48c-4d097fb15142" />
<img width="1058" height="780" alt="Screen Shot 2026-12-14 at 00 47 10 AM" src="https://github.com/user-attachments/assets/d85f0d26-1431-44ad-b7f5-5765b89145e4" />
<img width="1178" height="784" alt="Screen Shot 2026-12-14 at 00 39 55 AM" src="https://github.com/user-attachments/assets/8d773c9c-fa24-4d81-b5bc-34b8f5b4228b" />
<img width="1292" height="820" alt="Screen Shot 2026-12-14 at 00 36 39 AM" src="https://github.com/user-attachments/assets/5c03bfa9-1be3-4810-b380-9b931a88ad82" />
<img width="1178" height="821" alt="Screen Shot 2026-12-14 at 00 16 00 AM" src="https://github.com/user-attachments/assets/16115e39-fbc1-4dae-b523-a90dbb7430d1" />
<img width="1461" height="827" alt="Screen Shot 2026-12-14 at 00 02 52 AM" src="https://github.com/user-attachments/assets/c9f8b99f-7014-489f-80d3-40488bae4377" />
<img width="962" height="693" alt="Screen Shot 2026-12-13 at 23 55 39 PM" src="https://github.com/user-attachments/assets/f40d8fe4-f6b3-4f00-9cf6-230de798fe35" />
<img width="1914" height="947" alt="Screen Shot 2026-12-13 at 23 35 31 PM" src="https://github.com/user-attachments/assets/dd8cd7c2-da5f-485b-98d2-deb64cadcca5" />
<img width="1911" height="981" alt="Screen Shot 2026-12-13 at 23 31 52 PM" src="https://github.com/user-attachments/assets/f4dffc51-1e60-4257-8f49-9382bd2abffb" />
<img width="1348" height="782" alt="Screen Shot 2026-12-13 at 23 24 39 PM" src="https://github.com/user-attachments/assets/dfd34440-af54-4eb4-b6f2-6531f9670211" />
<img width="1886" height="946" alt="Screen Shot 2026-12-13 at 23 19 39 PM" src="https://github.com/user-attachments/assets/65dad4ed-99f5-4a39-a90b-c38af6a6cc5b" />
<img width="1916" height="1079" alt="Screen Shot 2026-12-13 at 23 16 10 PM" src="https://github.com/user-attachments/assets/75dcfb15-abfe-4161-ab13-ce8591fa38e4" />


# December 15 and 16: Routing, DRC Verification


So today I finally completed my 4 port USB hub finally my first project right from the schematics to the final design all have been succcessfully done,
and the DRC is finally clean with zero errors

The last part was a bit tricky where I did not know where and how to route but somehow, after some gruelling effort I somehow finlly completed it with clean circuits and tracks

and also before exporting i also rounded the sides and the corners to make it less sharper,and later when i checked with the 3D model, i realised that the usb c was not even visible and only after I checked multiple sources that I found out that this was not an issue and the kicad applicatin might not have the full 3d model for the usb c receptacle , which mght be the reason, other than that everything went quite well, and I learnt a lot of stuff in the past week, finally I exported the files and pushed all of it to github and make it open source under the mit license

**Total time spent: 8h** ( in two days)