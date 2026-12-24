# USB-Hub
-----------------------


A custom 4-port USB 2.0 hub PCB I designed in KiCad, built around the Microchip USB2514B. It takes power and data from a USB-C port (with 5.1k CC resistors), has an AMS1117 3.3V regulator for the hub chip, a 24MHz crystal, and four USB-A downstream ports. This is my first KiCad project.




## Table of Contents
- [Schematics](#schematics)
- [Bill of Materials](#bill-of-materials)
- [Repository Structure](#repository-structure)
- [Features & Hardware Architecture](#features--hardware-architecture)
- [License](#license)

<img width="1904" height="1064" alt="usb-hub-3d-top" src="https://github.com/user-attachments/assets/8e6cb812-77fe-4628-99be-18bc6fa03532" />


------------------------------

<img width="1904" height="1064" alt="usb-hub-3d-bottom" src="https://github.com/user-attachments/assets/cd9ceabb-82ca-4d8a-b646-9d91262f9206" />


------------------------------

<img width="678" height="511" alt="Screen Shot 2026-12-17 at 00 39 32 AM" src="https://github.com/user-attachments/assets/f76dbd3e-a95b-4673-a097-d07fa5ed987c" />


--------------------------



# Schematics
<img width="1451" height="1030" alt="Screen Shot 2026-12-17 at 22 43 28 PM" src="https://github.com/user-attachments/assets/1a079284-5850-4294-87c3-0a03418a55f2" />


-----------------------

| Parameter | Value |
| :--- | :--- |
| **Layers** | 2 (F.Cu, B.Cu) |
| **Min Clearance** | 0.125 mm (5 mil) |
| **Min Track Width** | 0.127 mm (5 mil) |
| **Vias (Pad / Drill)** | 0.50 mm / 0.30 mm (0.10 mm annular ring) |
| **Edge Rounding** | 3.0 mm corner fillet radius |
| **DRC Status** | 0 unconnected items, 0 DRC errors, 0 shorts |

------------------------------------


## Bill of Materials 

| Refs | Value | Footprint | Qty | DNP |
| :--- | :--- | :--- | :---: | :---: |
| C1 | 10uF | Capacitor_SMD:C_0603_1608Metric | 1 | |
| C2 | 10uF | Capacitor_SMD:C_0603_1608Metric | 1 | |
| C3 | 100nF | Capacitor_SMD:C_0603_1608Metric | 1 | |
| C4 | 100nF | Capacitor_SMD:C_0603_1608Metric | 1 | |
| C5 | 18pF | Capacitor_SMD:C_0603_1608Metric | 1 | |
| C6 | 18pF | Capacitor_SMD:C_0603_1608Metric | 1 | |
| C7 | 1uF | Capacitor_SMD:C_0603_1608Metric | 1 | |
| C8 | 1uF | Capacitor_SMD:C_0603_1608Metric | 1 | |
| D1 | LED | LED_SMD:LED_0603_1608Metric | 1 | |
| J1 | USB_C_Receptacle_USB2.0_16P | Connector_USB:USB_C_Receptacle_HRO_TYPE-C-31-M-12 | 1 | |
| J2 | USB_A | Connector_USB:USB_A_Molex_67643_Horizontal | 1 | |
| J3 | USB_A | Connector_USB:USB_A_Molex_67643_Horizontal | 1 | |
| J4 | USB_A | Connector_USB:USB_A_Molex_67643_Horizontal | 1 | |
| J5 | USB_A | Connector_USB:USB_A_Molex_67643_Horizontal | 1 | |
| R1 | 5.1k | Resistor_SMD:R_0603_1608Metric | 1 | |
| R2 | 5.1k | Resistor_SMD:R_0603_1608Metric | 1 | |
| R3 | 100k | Resistor_SMD:R_0603_1608Metric | 1 | |
| R4 | 100k | Resistor_SMD:R_0603_1608Metric | 1 | |
| R5 | 10k | Resistor_SMD:R_0603_1608Metric | 1 | |
| R6 | 12k | Resistor_SMD:R_0603_1608Metric | 1 | |
| R7 | 1k | Resistor_SMD:R_0603_1608Metric | 1 | |
| U1 | USB2514B_Bi | Package_DFN_QFN:QFN-36-1EP_6x6mm_P0.5mm_EP3.7x3.7mm | 1 | |
| U2 | AMS1117-3.3 | Package_TO_SOT_SMD:SOT-223-3_TabPin2 | 1 | |
| Y1 | 24MHz | Crystal:Crystal_SMD_3215-2Pin_3.2x1.5mm | 1 | |

-------------------------

## Repository Structure
- [BOM.csv](BOM.csv): Bill of Materials 
- [JOURNAL.md](JOURNAL.md): Build Log. or whatever I did
- hardware/: Native KiCad source files (.kicad_pro, .kicad_sch, .kicad_pcb)
- manufacturing/usb-hub-gerbers.zip:  RS-274X Gerber & Excellon drill archive
- manufacturing/gerbers/: Individual Gerber layers, drill file (.drl), and .gbrjob
- manufacturing/assembly/: usb-hub-bom.csv and usb-hub-cpl.csv
- docs/: Schematic PDF, PCB layer PDF, vector layout SVG, DRC JSON report, and 3D renders
- 3d/: Mechanical 3D STEP model (usb-hub.step) 

-----------------------------------------------------

## Features & Hardware Architecture
- **Hub Controller:** Microchip USB2514B_Bi .
- **Upstream Interface:** USB-C receptacle (J1, HRO_TYPE-C-31-M-12) with dual 5.1 kΩ pull-down resistors (R1, R2) on CC1/CC2 for proper powerong.
- **Downstream Ports:** 4× USB Type-A receptacles (J2–J5, Molex 67643) routed as USB_DP1–4 / USB_DM1–4 pairs.
- **Power Supply:** AMS1117-3.3 linear voltage regulator with 10 µF bulk (C1, C2), 1 µF (C7, C8), and 100 nF decoupling capacitors (C3, C4).
- **Clock:** 24 MHz SMD crystal with 18 pF load capacitors (C5, C6), 12 kΩ RBIAS resistor (R6), and 100 kΩ / 10 kΩ / 1 kΩ configuration and status LED (D1) resistors.
- **Board Geometry:** 2-layer stack-up with 3.0 mm rounded corners on Edge.Cuts and a continuous B.Cu ground connecte via GND vias.


## License


Released under the MIT license
