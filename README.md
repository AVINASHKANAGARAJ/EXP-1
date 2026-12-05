## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |K AVINASH  | **Reg. No.:** | 26018386 |
|---|---|---|---|
| **Date:** |05-12-2026 | **Batch / Section:** | 26ODJ153|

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

<img width="415" height="308" alt="image" src="https://github.com/user-attachments/assets/f38848ee-31d3-4699-9181-50e313f11783" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="458" height="353" alt="image" src="https://github.com/user-attachments/assets/d2f71ba2-5fd2-43d3-a6bf-de5916ef913b" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="787" height="506" alt="image" src="https://github.com/user-attachments/assets/0f4e99e0-c98d-4099-b988-8ff07849e02f" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1131" height="546" alt="image" src="https://github.com/user-attachments/assets/e04627cc-2859-4b1d-9f26-1e5b99911ef6" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 |16.68V  |27.8V  | 55.6V|100.05 |
| Practical |100 | 16.7V| 27.8V|55.6V | 100.1|

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |-1.48A |1.85A |0.56A | 52.63|
| Practical | 1.58A| 1.05A| 0.53A|52.6 |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="320" height="254" alt="image" src="https://github.com/user-attachments/assets/f55bf0b7-1120-493f-99ef-5379f0803fe2" />
<img width="290" height="90" alt="image" src="https://github.com/user-attachments/assets/10f1c191-c9c3-478b-a94b-59d9565bd660" />

**Figure 5:** KVL calculation


### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="274" height="155" alt="image" src="https://github.com/user-attachments/assets/103eecca-52e2-4b2b-9142-a62855d54384" />
<img width="356" height="355" alt="image" src="https://github.com/user-attachments/assets/496216d8-97f5-4845-ad60-340528afee90" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
