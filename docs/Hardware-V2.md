---
title: Hardware V2.0
---

## Hardware V2.0

### Overview
Version 1.1 of the Data Collection Board went through schematic and PCB layout revisions along with design rule checks, while final system testing and bring-up were completed on a breadboard. In a Version 2.0 revision, I would address power-rail flexibility, board layout and silkscreen clarity, and transition cleanly from breadboard validation to a finalized PCB design. Firmware and MCC integration files from the project provide additional context on how sensing, actuation, and console interfaces interact with the hardware.

### Schematic Reference & Revision Context
The project schematic and PCB revision archives document the evolution from initial layout passes through revised files, PDF exports, Gerber outputs, and DRC check reports. Using the schematic alongside those revision records makes it clear where power assumptions, routing constraints, and bring-up lessons intersect.

### Proposed Hardware V2.0 Improvements
* **Dual / Flexible Power Rail Support (9 V and 5 V)**
  * Team miscommunication around power expectations led to assuming a 9 V supply and overlooking a 5 V rail option, requiring schematic and PCB revisions.
  * Version 2.0 would explicitly support and document both 9 V and 5 V power paths and verify rail behavior before locking the schematic and PCB layout.
* **Breadboard-to-PCB Bring-Up Alignment**
  * Finishing validation on a breadboard proved functional and kept out-of-pocket material costs at zero dollars using on-hand parts.
  * Version 2.0 would carry verified breadboard connections, power and ground references, and test points straight into the finalized PCB design so board bring-up matches proven bench behavior.
* **Schematic & PCB Layout Polish**
  * Using the schematic and PCB revision history, Version 2.0 would tighten routing, keep sensitive signals and test points clear of noisy switching or power paths, and ensure silkscreen labels and release files stay matched.
  * Keeping schematic exports, PCB layout files, Gerber packages, and DRC reports aligned across revisions reduces confusion during assembly, inspection, and verification.
* **Hardware–Firmware Interface Clarity**
  * Aligning schematic pinouts and signal labels with the MCC configuration and C modules for LiDAR, motor control, console I/O, and scan math would make subsystem integration easier to test and debug.
  * Dedicated, clearly labeled test points and clean signal routing would speed up continuity, power-rail, and signal checks during hardware bring-up.
