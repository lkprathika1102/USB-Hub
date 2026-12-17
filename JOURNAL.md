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



<img width="1426" height="797" alt="Screen Shot 2026-12-15 at 22 07 34 PM" src="https://github.com/user-attachments/assets/3edd9ab5-d0d5-4d9b-9447-373cc1003899" />
<img width="1388" height="747" alt="Screen Shot 2026-12-15 at 22 10 43 PM" src="https://github.com/user-attachments/assets/a8f3871a-1778-49dc-a38d-5f25c7dff28c" />
<img width="760" height="731" alt="Screen Shot 2026-12-15 at 22 16 09 PM" src="https://github.com/user-attachments/assets/4ca70597-dccb-493d-baab-c66d73edb785" />
<img width="1212" height="685" alt="Screen Shot 2026-12-15 at 22 22 29 PM" src="https://github.com/user-attachments/assets/fe653f69-0a69-49f8-a111-a75baff8fee1" />
<img width="1904" height="985" alt="Screen Shot 2026-12-15 at 22 37 17 PM" src="https://github.com/user-attachments/assets/dea786b1-3994-4299-8c99-f46dd60816d6" />
<img width="874" height="799" alt="Screen Shot 2026-12-15 at 22 45 39 PM" src="https://github.com/user-attachments/assets/15eac7c1-4a25-4ba5-a276-71d2e7e4de5b" />
<img width="1312" height="842" alt="Screen Shot 2026-12-15 at 22 48 50 PM" src="https://github.com/user-attachments/assets/21f00d35-91c5-43fe-8a22-1b489c7858aa" />
<img width="862" height="771" alt="Screen Shot 2026-12-15 at 23 14 45 PM" src="https://github.com/user-attachments/assets/2dd4aee0-e1b6-4f03-b541-384dd745528a" />
<img width="1681" height="840" alt="Screen Shot 2026-12-15 at 23 17 10 PM" src="https://github.com/user-attachments/assets/b21e9b06-2c48-4b5c-9fc6-747406702fa7" />
<img width="865" height="748" alt="Screen Shot 2026-12-15 at 23 40 50 PM" src="https://github.com/user-attachments/assets/bfd581e2-c9db-4e29-a6c6-ef3db9291ca2" />
<img width="679" height="659" alt="Screen Shot 2026-12-15 at 23 44 53 PM" src="https://github.com/user-attachments/assets/86a8072a-36e2-438e-a65a-061248ba7a29" />
<img width="1090" height="771" alt="Screen Shot 2026-12-15 at 23 44 59 PM" src="https://github.com/user-attachments/assets/da0d76d2-cbd6-4173-bb4f-f0c4603aec45" />
<img width="1090" height="780" alt="Screen Shot 2026-12-15 at 23 45 03 PM" src="https://github.com/user-attachments/assets/a2559374-f92d-446f-8997-c17f58b897c3" />
<img width="1913" height="979" alt="Screen Shot 2026-12-15 at 23 52 19 PM" src="https://github.com/user-attachments/assets/4b8f05f5-10ec-4bbb-931d-6357b7091bec" />
<img width="884" height="337" alt="Screen Shot 2026-12-16 at 00 02 50 AM" src="https://github.com/user-attachments/assets/086eb406-22c0-4344-b2bd-dd78510eb323" />
<img width="1111" height="772" alt="Screen Shot 2026-12-16 at 00 05 17 AM" src="https://github.com/user-attachments/assets/97ba6a5d-946b-40e8-92dc-40f175f2b939" />
<img width="1249" height="720" alt="Screen Shot 2026-12-16 at 00 08 31 AM" src="https://github.com/user-attachments/assets/5ae47843-1454-4f11-8fa8-88154a4019d2" />
<img width="451" height="556" alt="Screen Shot 2026-12-16 at 17 36 59 PM" src="https://github.com/user-attachments/assets/b7b3220b-cbe1-458b-8068-f701d718457f" />
<img width="725" height="604" alt="Screen Shot 2026-12-16 at 17 39 13 PM" src="https://github.com/user-attachments/assets/d6ec0ced-42bf-4a5d-8dba-3ee53351e4a4" />
<img width="1594" height="741" alt="Screen Shot 2026-12-16 at 17 46 07 PM" src="https://github.com/user-attachments/assets/523fbccd-5ded-4402-8d79-25e320f5bbf3" />
<img width="1490" height="744" alt="Screen Shot 2026-12-16 at 17 51 05 PM" src="https://github.com/user-attachments/assets/8c1f434a-d164-42f9-ae9f-d3eefb153cd4" />
<img width="1305" height="573" alt="Screen Shot 2026-12-16 at 17 57 24 PM" src="https://github.com/user-attachments/assets/a1c467bf-d922-482b-b0f8-7a97e7181f99" />
<img width="1426" height="693" alt="Screen Shot 2026-12-16 at 17 57 33 PM" src="https://github.com/user-attachments/assets/c9e6d1e9-b082-44ea-b8c2-4aee3df834e8" />
<img width="1531" height="782" alt="Screen Shot 2026-12-16 at 23 38 46 PM" src="https://github.com/user-attachments/assets/cd0f7019-0613-4bf2-86ba-72fe2834b9fc" />
<img width="908" height="520" alt="Screen Shot 2026-12-16 at 23 40 20 PM" src="https://github.com/user-attachments/assets/c9174d0c-533e-44ce-bbab-e90d6f65aafb" />
<img width="1353" height="652" alt="Screen Shot 2026-12-16 at 23 44 02 PM" src="https://github.com/user-attachments/assets/9c811e29-17c5-4b90-843b-67ce3e2ab453" />
<img width="1920" height="1080" alt="Screen Shot 2026-12-16 at 23 48 59 PM" src="https://github.com/user-attachments/assets/6281e796-95f5-477e-b6cd-7e7a73d8a19d" />
<img width="1920" height="1080" alt="Screen Shot 2026-12-16 at 23 55 10 PM" src="https://github.com/user-attachments/assets/a9a2aa43-992d-42fd-bcda-33672e29654b" />
<img width="1449" height="949" alt="Screen Shot 2026-12-17 at 00 03 55 AM" src="https://github.com/user-attachments/assets/17fa5613-9e32-4241-bd16-d3ac474810f1" />
<img width="1920" height="1080" alt="Screen Shot 2026-12-17 at 00 05 28 AM" src="https://github.com/user-attachments/assets/cae25ea0-4e57-42a7-b2c0-513531c7fe83" />
<img width="1920" height="1080" alt="Screen Shot 2026-12-17 at 00 06 57 AM" src="https://github.com/user-attachments/assets/2a6e8f02-5dab-4790-85bd-8906470967ab" />
<img width="1920" height="1080" alt="Screen Shot 2026-12-17 at 00 19 26 AM" src="https://github.com/user-attachments/assets/40280074-0875-4c2d-b124-e52c2272b6c1" />
<img width="1450" height="785" alt="Screen Shot 2026-12-17 at 00 22 08 AM" src="https://github.com/user-attachments/assets/8523d247-a23b-4c34-be7e-0f396bf1230c" />
<img width="1537" height="763" alt="Screen Shot 2026-12-17 at 00 24 15 AM" src="https://github.com/user-attachments/assets/5bb124d2-73e8-4794-b010-7b563fc382de" />
<img width="631" height="472" alt="Screen Shot 2026-12-17 at 00 25 22 AM" src="https://github.com/user-attachments/assets/68dcc976-473d-48e6-9e5c-2db83eec2790" />
<img width="678" height="511" alt="Screen Shot 2026-12-17 at 00 39 32 AM" src="https://github.com/user-attachments/assets/577c7b5d-28e3-4f3d-ba53-7b12483c5d00" />
So this is the very final result of the project, that I put my heart and soul in,  

## Total Time Taken to complete the entire project 10.5 hours
