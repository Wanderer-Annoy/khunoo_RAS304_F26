---
title: Welcome
tags:
  - ras-304
  - datasheet
  - team-105
  - hardware-v1.1
---
<center>
<font size="6">Khun Oo Datasheet</font><br>
as part of<br>
<font size="8">RAS 304 Individual Datasheet & Final Report</font><br>
for<br>
<font size="5">Team 105</font><br>

<strong>Updated: December 2026</strong>
</center>

## Introduction

- This is the individual hardware datasheet and final project documentation repository for **Khun Oo** on **Team 105** for **RAS 304** (Embedded Systems).
- It presents the hardware and firmware progression for the **Data Collection Board v1.1**—including schematic updates, PCB revisions, DRC reports, and PIC MCC/C modules—with links to the [Team 105 Report Website](https://ras304-f26-105.github.io/RAS304-F26-105/) and [Team Report](https://embedded-systems-design.github.io/EGR304TeamReport/).

### Project Summary

- **Final Design & Workflow:** Developed and version-controlled in Git and VS Code, encompassing [Data_Collection_Board_v1_1_Revised.zip](Data_Collection_Board_v1_1_Revised.zip) (KiCad schematic/PCB files, PDFs, Gerbers, `DRC.rpt`, and fix notes) and [DataCollection_MCC.zip](DataCollection_MCC.zip) (PIC MCC setup and C source/header files for LiDAR, motor, console, and scan math).
- **Team & System Context:** Aligned with **Team 105**'s system architecture and final report requirements so power rails, sensing/actuation interfaces, and verification artifacts remain consistent across individual and team pages.

### My Contribution & Reflection

- **Team Communication & Alignment:** Communication gaps across the team around power expectations and interface assumptions created ambiguity during hardware revisions.
- **9 V vs. 5 V Power Assumption:** Because of that miscommunication, I initially assumed the board would only receive a 9 V supply and overlooked supporting a 5 V rail option, prompting a schematic change.
- **Schematic & PCB Revision Impact:** Updating the schematic to address the voltage assumption also required revising the PCB layout ([Data_Collection_Board_v1_1_Revised.zip](Data_Collection_Board_v1_1_Revised.zip)) and re-running design rule checks (`DRC.rpt`).
- **Breadboard vs. Cost Takeaway:** While the PCB went through revision and verification, prototyping and finishing validation on a breadboard highlighted how existing on-hand materials can keep project cost at zero dollars when budget and schedule constraints tighten.
- **Key Takeaway:** Verifying power rails, supply options, and subsystem interfaces early with teammates prevents late-stage schematic and PCB rework.

### Datasheet Sections & Navigation

- **[Block Diagram](https://wanderer-annoy.github.io/khunoo_RAS304_F26/01-Block-Diagram/Block-Diagram/):** Final hardware block diagram (`individual-block-diagram.png`) and system architecture overview showing how power distribution (9 V / 5 V), sensor/LiDAR data collection, PIC microcontroller processing, motor/actuator outputs, and serial console/debug interfaces connect to satisfy Team 105 product requirements without UART5/PPS dependencies.
- **[Component Selection & MCC](https://wanderer-annoy.github.io/khunoo_RAS304_F26/02-Component-Selection/Component-Selection/):** Major components selected, design trade-offs, and PIC MCC/firmware modules ([DataCollection_MCC.zip](DataCollection_MCC.zip): `MCC_SETUP.md`, `main.c`, `config.h`, `mcc_glue.h`, `team_stubs.c/.h`, `lidar.c/.h`, `motor.c/.h`, `console.c/.h`, and `scan_math.h`).
- **[Bill of Materials (BOM)](https://wanderer-annoy.github.io/khunoo_RAS304_F26/03-BOM/BOM/):** Final component list, part numbers, and cost breakdown.
- **[Schematic Design](https://wanderer-annoy.github.io/khunoo_RAS304_F26/04-Schematic/schematic/):** Rendered schematic images, high-resolution PDFs (`Data Collection Board v1.1.pdf`, `Data Collection Board.pdf`), and ECAD project archives.
- **[Power Budget](https://wanderer-annoy.github.io/khunoo_RAS304_F26/05-Power-Budget/Power-Budget/):** Updated power budget table, power-draw estimation notes, and the zero-dollar on-hand materials conclusion.
- **[PCB Design](https://wanderer-annoy.github.io/khunoo_RAS304_F26/PCB-design/):** PCB layout views, Gerber layers, DRC reports, and [Data_Collection_Board_v1_1_Revised.zip](Data_Collection_Board_v1_1_Revised.zip).
- **[Hardware V2.0](https://wanderer-annoy.github.io/khunoo_RAS304_F26/Hardware-V2/):** Version 2.0 hardware improvements grounded in the schematic, lessons from the 9 V/5 V power revision, and breadboard validation.
- **[Resources](https://wanderer-annoy.github.io/khunoo_RAS304_F26/Resource/):** Repository-hosted `.zip` archives for the MPLAB X / MCC code ([DataCollection_MCC.zip](DataCollection_MCC.zip)), revised ECAD/Gerber package ([Data_Collection_Board_v1_1_Revised.zip](Data_Collection_Board_v1_1_Revised.zip)), and supporting project files.
