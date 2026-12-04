## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:D.Likitha | | **Reg. No.:26018157 | |
|---|---|---|---|
| **Date:** | | **Batch / Section:2026-2030| |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

<img width="1179" height="939" alt="WhatsApp Image 2026-12-04 at 10 44 32 PM" src="https://github.com/user-attachments/assets/3bdf279f-24d4-499d-9815-a4d7882bf4bd" />

**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

<img width="1129" height="733" alt="WhatsApp Image 2026-12-04 at 10 45 07 PM" src="https://github.com/user-attachments/assets/bf290627-a26e-48f1-a181-bb164e92dbd0" />


## B. CROSS CONNECTION

### Circuit diagram

<img width="1252" height="940" alt="WhatsApp Image 2026-12-04 at 10 46 24 PM" src="https://github.com/user-attachments/assets/c0db47d9-aec3-4021-8f79-b7e5d7304ab8" />


**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

<img width="1050" height="631" alt="WhatsApp Image 2026-12-04 at 10 47 08 PM" src="https://github.com/user-attachments/assets/3cd59b1a-5ce3-4f4e-bb9e-8ff8780da86d" />


## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

<img width="1201" height="537" alt="WhatsApp Image 2026-12-04 at 10 48 21 PM" src="https://github.com/user-attachments/assets/c9ff44dd-8d1d-4caf-b252-be74f620f90e" />


**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

<img width="955" height="487" alt="WhatsApp Image 2026-12-04 at 10 49 00 PM" src="https://github.com/user-attachments/assets/ffd29f17-746e-4745-a2a7-3156084b4e8c" />


**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
