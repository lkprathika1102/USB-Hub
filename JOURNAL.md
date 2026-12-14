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