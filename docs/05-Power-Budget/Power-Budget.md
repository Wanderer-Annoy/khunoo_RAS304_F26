---
title: Power Budget
---
## Power Budget Analysis

The power budget for the Data Collection Board is summarized in the sections below, detailing major component current consumption, power rails, external source connections from the team Power Board, and calculated battery life.

### Part 1: Main Components and +12V Rail
![Data Collection Power Budget Part 1](DCPB.png)

### Part 2: +5V, +3.3V Rails, and External Power Source 1
![Data Collection Power Budget Part 2](DCPB2.png)

### Part 3: External Power Source 2, Battery Life, and Notes
![Data Collection Power Budget Part 3](DCPB3.png)
## Major Component Selection

### Microcontroller

**PIC18F57Q43 Curiosity Nano**

| Specification | Selection |
| --- | --- |
| Component | PIC18F57Q43 Curiosity Nano |
| Part Number | DM164150 |
| Quantity | 1 |
| Logic Level | 3.3 V |
| Communication | UART |
| Power Source | Team Power Board |
| Power Connection | P1 — VLOGIC / GND |

**Purpose:**  
The PIC18F57Q43 Curiosity Nano coordinates incoming trigger and scanning information, buffers collected scan samples, and communicates with the other embedded-system boards.

### Communication Connections

| Connector | Connected Board | Interface | Purpose |
| --- | --- | --- | --- |
| J1 | Trigger Board | UART TX/RX | Receives scan requests and trigger information |
| J2 | Laser / Scanning Board | UART TX/RX | Exchanges LiDAR and scanning information |
| J3 | Interpretation Board | UART TX/RX | Sends collected information for interpretation |

The Laser / Scanning Board documentation specifies **3.3 V UART signals** for the J2 connection to the Data Collection Board. Therefore, 3.3 V logic is currently used as a design assumption for the Data Collection Board.

> **Note:** The microcontroller was selected for the project and therefore does not require a three-option component-selection comparison. It is still included in the power budget because it consumes power.

---

## Power Architecture

The Data Collection Board does not contain its own battery or primary system power source. Power is supplied by the team's Power Board.

The Power Board contains the battery pack, protection and switching circuitry, voltage regulation, and power distribution circuitry.

The Data Collection Board receives power through:

- **P1 — VLOGIC**
- **P1 — GND**

The UART ribbon cables **J1, J2, and J3** are used for communication and are separate from the primary power connection.

### VLOGIC Power Rail

| Component | Part Number | Supply | Quantity | Maximum Current |
| --- | --- | --- | ---: | ---: |
| PIC18F57Q43 Curiosity Nano | DM164150 | 3.3 V logic | 1 | TBD |

A **25% safety margin** is applied to the total required current.

**Power budget calculation:**

`Required VLOGIC Current = Subtotal Current × 1.25`

The final absolute-maximum current is currently marked **TBD** because it must be supported by the appropriate component datasheet rather than estimated from a connector or regulator current rating.

---

## Power Source

| Specification | Current Selection |
| --- | --- |
| Source | Team Power Board |
| Connection | P1 |
| Rails | VLOGIC / GND |
| Local Battery | None |
| Local Primary Regulator | None currently specified |
| Available P1 Current | TBD |
| Final VLOGIC Voltage | TBD by team power design |

The team Power Board distributes dedicated power connections to each subsystem. **P1** is assigned to the Data Collection Board.

The final available current and finalized VLOGIC specification will be updated after the Power Board design is completed.

---

## Power Budget

The Data Collection Board power budget is provided below.

[**Download Data Collection Power Budget.xlsx**](https://github.com/Wanderer-Annoy/khunoo_RAS304_F26/raw/refs/heads/main/docs/Data%20Collection%20Power%20Budget.xlsx)

The power budget includes:

- Major powered components
- Component quantities
- Supply voltage
- Maximum current
- VLOGIC power rail
- 25% current safety margin
- Power Board P1 connection
- External power source information
- Remaining-current calculations

---

### Final Power Budget Summary

#### Major Powered Components & VLOGIC Rail (`+5 V` Input from Power Board `P1`)

| Component Name | Part Number | Supply Voltage | Qty. | Max Current (mA) | Total Current (mA) | Notes |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| PIC18F57Q43 Curiosity Nano | `DM164150` | +5 V VIN (3.3 V onboard logic) | 1 | 100 | 100 | Active MCU running UART1/2/3, scan math, and status LEDs |
| **Subtotal Required Current** | — | — | — | — | **100** | Sum of active board components |
| **Safety Margin (25%)** | — | — | — | — | **25** | `100 mA × 0.25` per course template |
| **Total Required Current (with Margin)** | — | — | — | — | **125** | `100 mA × 1.25` worst-case budget |

#### External Power Source Allocation (Team 105 Power Board)

| Parameter | Specification |
| :--- | :--- |
| **External Source** | Team 105 Power Board (`+5 V LOGIC` output via `J4` to Data Collection `P1`)[cite: 30, 32, 52] |
| **Supplied Voltage** | +5 V DC regulated (`VLOGIC` / `GND`)[cite: 30, 52] |
| **Available Rail Current** | 300 mA (Team Power Board `+5 V LOGIC` rail limit)[cite: 32] |
| **Total Required Current (with 25% Margin)** | 125 mA |
| **Remaining Current Headroom** | **175 mA** (`300 mA − 125 mA`) |
| **Onboard Local Battery / Primary Regulator** | None (centralized on Team Power Board; Curiosity Nano onboard LDO regulates 5 V to 3.3 V)[cite: 52, 53] |

---

### Communication & Power Interfaces

| Connector | Connected Subsystem | Interface | Role |
| :--- | :--- | :--- | :--- |
| **P1** | Team Power Board (`J4`) | `VLOGIC (+5 V)` / `GND` | Dedicated regulated power input for the Data Collection Board[cite: 32, 52] |
| **J1** | Trigger Board | UART `TX` / `RX` | Receives scan requests and trigger events[cite: 51] |
| **J2** | Laser / Scanning Board | UART `TX` / `RX` | Exchanges LiDAR distance and scanning data[cite: 51] |
| **J3** | Interpretation Board | UART `TX` / `RX` | Transmits buffered scan packets for audio/haptic alerts[cite: 43, 51] |

---

### Conclusions & Design Takeaways

* **Sufficient Rail Headroom:** With a worst-case budgeted draw of **125 mA** (including the 25% safety margin) against the Power Board's **300 mA** `+5 V LOGIC` allocation, the Data Collection Board leaves **175 mA** of unused current margin and does not overload the shared supply[cite: 32, 50].
* **9 V vs. 5 V Supply Alignment Lesson:** Earlier team miscommunication led to assuming a 9 V supply path rather than leveraging the Power Board's regulated +5 V logic output, requiring schematic and PCB revisions (`Data_Collection_Board_v1_1_Revised.zip`)[cite: 26, 28, 30]. Confirming exact rail voltages (`+5 V LOGIC` vs. `+12 V` pass-through) across boards before layout prevents unnecessary onboard regulation[cite: 28, 30].
* **Zero-Dollar On-Hand Execution:** Because the Curiosity Nano includes onboard 3.3 V regulation and accepts +5 V directly from the Team Power Board (or USB during standalone bench testing), final system integration and verification were completed on a breadboard using existing on-hand materials at **$0** additional component cost.

