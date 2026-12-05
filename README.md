## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |  | **Reg. No.:** |  |
|---|---|---|---|
| **Date:** | | **Batch / Section:** | |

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



<img width="797" height="431" alt="Screenshot 2026-12-05 081726" src="https://github.com/user-attachments/assets/00f41fc6-3041-4ff0-af24-fb456f45a57b" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram


<img width="782" height="437" alt="image" src="https://github.com/user-attachments/assets/81952a13-8d72-4094-90be-9f8f1a9161d5" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation


<img width="820" height="432" alt="Screenshot 2026-12-05 081841" src="https://github.com/user-attachments/assets/6d8a926f-8379-4288-a2b1-b2941ec84a2a" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation


<img width="798" height="406" alt="image" src="https://github.com/user-attachments/assets/aa29dfa3-2f88-45a3-a048-a0c4d121ace8" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |  |  |  | | |
| Practical | | | | | |
<img width="770" height="497" alt="Screenshot 2026-12-05 082746" src="https://github.com/user-attachments/assets/952b8592-6d19-4b8a-9b72-8cfa4b86ccd1" />



### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | | | | | | |
| Practical | | | | | | |
<img width="707" height="451" alt="Screenshot 2026-12-05 082814" src="https://github.com/user-attachments/assets/c45efff3-08f2-4ef5-8b10-041c988a17ae" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.


<img width="822" height="781" alt="Screenshot 2026-12-05 082019" src="https://github.com/user-attachments/assets/f309ca86-e148-4c6c-80d6-d347d87d2eda" />
<img width="783" height="686" alt="Screenshot 2026-12-05 082114" src="https://github.com/user-attachments/assets/55f9afaa-0b46-459b-a69e-d723246e1aef" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.


<img width="750" height="762" alt="Screenshot 2026-12-05 082638" src="https://github.com/user-attachments/assets/3720fa89-44a2-4b7e-b4d6-fcb4c7fe8510" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
