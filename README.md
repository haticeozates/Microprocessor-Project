# Intelligent Logistics Tracking System with Pattern Recognition Protocol

## Project Overview
This project was developed as a final project for the **Microprocessors and Microcontrollers** course.  
It simulates a secure and intelligent **Logistics Tracking System** using the **DEEDS (Digital Electronics Education and Design Suite)** simulator.

The system consists of **two DMC8 microprocessors** communicating via an **8-bit parallel data bus** with a **Bidirectional Handshaking Protocol**.

Unlike standard data transmission projects, this system implements a novel **Nibble-Masking Decision Algorithm**.  
The **Sender unit** classifies input codes into specific logistics stages (*Order Received, Preparing, In Transit, Delivered*) and transmits a corresponding status pattern to the **Receiver unit**, which visualizes the result on an LED dashboard.

---

## Group Members
This was a six-person team project for a university microprocessor course. Team members' names and student IDs are not published here without their consent.

---

## Key Features
- **Novelty:** Implements a *Nibble-Masking Decision Algorithm* using assembly-level logical instructions (AND, CP) to classify input data instead of directly forwarding raw values.
- **Communication:** Robust **Bidirectional Handshaking (READY / ACK)** implemented with a **Polling-based mechanism** to prevent data loss.
- **Interface:**  
  - Hexadecimal Keypad (Sender – Port C) for input  
  - Zoning LED Bar (Receiver – Port D) for output visualization
- **Reliability:** Hardware-based flow control ensures deterministic behavior and zero data loss during transmission.
- **Design Choice:** Polling-based handshaking was preferred over interrupts to maintain simplicity and deterministic timing within the DMC8 architecture.

---

## How to Run the Simulation

1. **Install DEEDS**  
   Make sure the latest version of the **DEEDS Simulator** is installed.

2. **Open the Circuit**  
   Open the file `Project.pbs` using the DEEDS Circuit Simulator.

3. **Load Assembly Codes**
   - Right-click on the **Left Processor (Sender)**  
     → *Load Source Code* → select `Sender.mc8`
   - Right-click on the **Right Processor (Receiver)**  
     → *Load Source Code* → select `Receiver.mc8`

4. **Run the Simulation**  
   Press the **Play (Animate)** button on the toolbar.

5. **Reset the System**  
   Toggle the **Reset switch (Logic Input 1)** to initialize both processors.

6. **Test the System**  
   Use the **Hexadecimal Keypad** to enter input codes according to the logistics scenario below.

---

## Logistics Scenario (LED Legend)

The system analyzes the input code and determines the shipment status.  
The LED Bar (Receiver – Port D) is divided into **four zones** based on the pattern recognition logic:

| Input Pattern | Logic Check | Example Inputs | LED Zone | Status Meaning |
|--------------|------------|---------------|---------|----------------|
| No `A`       | No Match   | 25, 93, F1    | 🔴 Red (Bottom) | Order Received |
| Starts with `A` | High Nibble = A | A1, A5, A9 | 🟡 Yellow (Mid-Low) | Preparing |
| Ends with `A` | Low Nibble = A | 1A, 5A, 9A | 🔵 Blue (Mid-High) | In Transit |
| Exactly `AA` | Full Match | AA | 🟢 Green (Top) | Delivered |

---

## File Structure
- `Project.pbs` – Main circuit design file (DEEDS Circuit)
- `Sender.mc8` – Assembly source code for the Sender Unit (Logistics Command Terminal)
- `Receiver.mc8` – Assembly source code for the Receiver Unit (Shipment Tracking Monitor)
- `FINAL PROJECT REPORT.docx` – Detailed project documentation and report
