## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |Ajay Karthick R  | **Reg. No.:** | 212225230007 |
|---|---|---|---|
| **Date:** |27-10-2026 | **Batch / Section:** | 26OD2248|

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram
<img width="1600" height="1090" alt="image" src="https://github.com/user-attachments/assets/b5b341e5-6a09-43c7-832d-03a9e175626c" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="1600" height="1164" alt="WhatsApp Image 2026-12-07 at 11 00 28 AM" src="https://github.com/user-attachments/assets/52e6d966-6287-4f22-8e00-c321c55241b6" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1917" height="1078" alt="Screenshot 2026-10-27 155353" src="https://github.com/user-attachments/assets/96d28dd0-0df2-47f9-bd9e-8be0404827e2" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1917" height="1078" alt="Screenshot 2026-10-27 160806" src="https://github.com/user-attachments/assets/b06255d6-6905-4457-8be0-7c2ebc5cb45d" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements
<img width="1600" height="900" alt="image" src="https://github.com/user-attachments/assets/3a088c8d-8c62-4e3b-a368-e9c8912eaa92" />


### B. KCL – Current measurements
<img width="1600" height="1005" alt="image" src="https://github.com/user-attachments/assets/ba155466-198f-4175-8938-bd7ea3e231f0" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.
<img width="1600" height="1339" alt="image" src="https://github.com/user-attachments/assets/0ea5101b-3dcb-45fd-8683-58a504621f0b" />
<img width="1600" height="578" alt="image" src="https://github.com/user-attachments/assets/419b5ed1-7224-44b5-9611-6b518acf1e95" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1528" height="1600" alt="image" src="https://github.com/user-attachments/assets/58d41e90-e6cd-4943-970c-a51ee70b9320" />
<img width="1600" height="1547" alt="image" src="https://github.com/user-attachments/assets/04b38b0b-6400-4270-8c61-b97ad99cce70" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
