# Digital Logic Design – Task 1

A digital logic design project built using **Logisim-evolution (v 2.13.8)**. The project covers fundamental combinational circuits: basic logic gates and binary adders (Half Adder and Full Adder), with simulation screenshots for every input combination.

---

## Table of Contents

- [Overview](#overview)
- [Tool Used](#tool-used)
- [Repository Structure](#repository-structure)
- [Logic Gates](#logic-gates)
- [Half Adder](#half-adder)
- [Full Adder](#full-adder)
- [References](#references)

---

## Overview

This project demonstrates the design and simulation of basic digital logic circuits:

1. **Logic Gates** – NOT, AND, OR, NAND, NOR, XOR
2. **Half Adder** – adds two 1-bit inputs, produces Sum and Carry
3. **Full Adder** – adds three 1-bit inputs (A, B, Carry-in), produces Sum and Carry-out

All circuits are simulated in Logisim-evolution and verified against their truth tables.

---

## Tool Used

| Tool | Version |
|------|---------|
| [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) | 2.13.8 |

---

## Repository Structure

```
Maincrafts-Task_1/
├── Gates/
│   ├── Sreenshots/          # Simulation screenshots for each input combo
│   │   ├── G00.png          # A=0, B=0
│   │   ├── G01.png          # A=0, B=1
│   │   ├── G10.png          # A=1, B=0
│   │   └── G11.png          # A=1, B=1
│   └── Truth_table.pdf      # Truth tables for all gates
│
├── Adder/
│   ├── half_adder/
│   │   └── screenshots/     # Simulation screenshots for each input combo
│   │       ├── HA00.png     # A=0, B=0
│   │       ├── HA01.png     # A=0, B=1
│   │       ├── HA10.png     # A=1, B=0
│   │       └── HA11.png     # A=1, B=1
│   ├── Full_adder/
│   │   └── Screenshots/     # Simulation screenshots for each input combo
│   │       ├── FA000.png    # A=0, B=0, Cin=0
│   │       ├── FA001.png    # A=0, B=0, Cin=1
│   │       ├── FA010.png    # A=0, B=1, Cin=0
│   │       ├── FA011.png    # A=0, B=1, Cin=1
│   │       ├── FA100.png    # A=1, B=0, Cin=0
│   │       ├── FA101.png    # A=1, B=0, Cin=1
│   │       ├── FA110.png    # A=1, B=1, Cin=0
│   │       └── FA111.png    # A=1, B=1, Cin=1
│   └── Half Adder and Full Adder.pdf
│
└── VLSI_Design_Flow.pdf
```

---

## Logic Gates

Six fundamental logic gates are implemented and simulated:

| Gate | Symbol | Description |
|------|--------|-------------|
| NOT  | `¬A`   | Inverts the input |
| AND  | `A · B` | Output is 1 only when both inputs are 1 |
| OR   | `A + B` | Output is 1 when at least one input is 1 |
| NAND | `¬(A · B)` | Complement of AND |
| NOR  | `¬(A + B)` | Complement of OR |
| XOR  | `A ⊕ B` | Output is 1 when inputs differ |

**Truth Table (2-input gates)**

| A | B | NOT A | AND | OR | NAND | NOR | XOR |
|---|---|-------|-----|----|------|-----|-----|
| 0 | 0 |   1   |  0  |  0 |  1   |  1  |  0  |
| 0 | 1 |   1   |  0  |  1 |  1   |  0  |  1  |
| 1 | 0 |   0   |  0  |  1 |  1   |  0  |  1  |
| 1 | 1 |   0   |  1  |  1 |  0   |  0  |  0  |

**Simulation screenshot:**

![Gates Simulation](https://github.com/user-attachments/assets/045a7f4f-2dc0-46b2-8bb7-b405c930747c)

---

## Half Adder

A Half Adder adds two 1-bit binary inputs (**A** and **B**) and produces a **Sum** and a **Carry** output.

**Boolean Expressions:**
- `Sum = A ⊕ B` (XOR)
- `Carry = A · B` (AND)

**Truth Table:**

| A | B | Sum | Carry |
|---|---|-----|-------|
| 0 | 0 |  0  |   0   |
| 0 | 1 |  1  |   0   |
| 1 | 0 |  1  |   0   |
| 1 | 1 |  0  |   1   |

---

## Full Adder

A Full Adder adds three 1-bit inputs (**A**, **B**, and **Carry-in**) and produces a **Sum** and a **Carry-out** output. It can be cascaded to build multi-bit adders.

**Boolean Expressions:**
- `Sum = A ⊕ B ⊕ Cin`
- `Cout = (A · B) + (Cin · (A ⊕ B))`

**Truth Table:**

| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
| 0 | 0 |  0  |  0  |  0   |
| 0 | 0 |  1  |  1  |  0   |
| 0 | 1 |  0  |  1  |  0   |
| 0 | 1 |  1  |  0  |  1   |
| 1 | 0 |  0  |  1  |  0   |
| 1 | 0 |  1  |  0  |  1   |
| 1 | 1 |  0  |  0  |  1   |
| 1 | 1 |  1  |  1  |  1   |

**Simulation screenshot:**

![Half Adder and Full Adder Simulation](https://github.com/user-attachments/assets/4f1b5abf-13a1-4217-a5c4-be6aa824e895)

---

## References

- [Logisim-evolution GitHub](https://github.com/logisim-evolution/logisim-evolution)
- [`VLSI_Design_Flow.pdf`](./VLSI_Design_Flow.pdf) – VLSI design flow documentation
- [`Half Adder and Full Adder.pdf`](./Adder/Half%20Adder%20and%20Full%20Adder.pdf) – Adder design documentation
- [`Truth_table.pdf`](./Gates/Truth_table.pdf) – Logic gate truth tables
