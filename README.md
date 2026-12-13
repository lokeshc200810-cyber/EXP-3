## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** | | **Reg. No.:** | |
|---|---|---|---|
| **Date:** | | **Batch / Section:** | |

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

<img width="1042" height="475" alt="Screenshot 2026-12-13 125941" src="https://github.com/user-attachments/assets/c366f158-2693-49d0-bb8a-ba52dca5f623" />


**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection

<img width="1032" height="582" alt="Screenshot 2026-12-13 130003" src="https://github.com/user-attachments/assets/c3ab1eea-7723-4fbe-98da-721e1223ee7c" />




## B. CROSS CONNECTION

### Circuit diagram

<img width="1045" height="545" alt="Screenshot 2026-12-13 130025" src="https://github.com/user-attachments/assets/5bce0783-b0fc-41e7-a954-9f5ed6e436a4" />


**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection

<img width="1037" height="595" alt="Screenshot 2026-12-13 130039" src="https://github.com/user-attachments/assets/4cc5ed67-b5fc-4d2a-abac-1402b59c1131" />




## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation

<img width="1042" height="475" alt="Screenshot 2026-12-13 125941" src="https://github.com/user-attachments/assets/350d5e36-fe6f-4453-8a5d-0eeb88e45281" />


**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

<img width="1045" height="545" alt="Screenshot 2026-12-13 130025" src="https://github.com/user-attachments/assets/3a90c6bc-3dbb-4868-8626-4cce36b1764d" />


**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
