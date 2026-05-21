# Digital Logic Design Lab – Synchronous Counter

> **Course:** DIGITAL LOGIC DESIGN LAB  
> **Institution:** Arab American University – Palestine (AAUP)  
> **Instructor:** Dr. Asem | **Supervisor:** Dr. Iyas  
> **Student:** Aseel Atiya | **Partner:** Roa'a Sawaftah  
> **Section:** 3 | **Date:** 26/1

---

## Objective

- Apply JK flip-flops in a practical counter design
- Design and implement a **synchronous counter** using JK flip-flops
- Understand state machines and sequential logic design

---

## Introduction

Digital systems consist of two types of circuits:

- **Combinational Logic Circuits** – Output depends only on current inputs (e.g., logic gates)
- **Sequential Circuits** – Output depends on current inputs and past state (e.g., flip-flops, registers, counters)

Counters are sequential circuits with two types:
- **Synchronous Counter** – All flip-flops share the same clock signal; state changes simultaneously
- **Asynchronous Counter** – Flip-flops are triggered in a chain; state changes ripple through

This experiment implements a **synchronous counter**.

---

## Counter Specification

The counter counts through the following sequence and repeats:

**0 → 2 → 5 → 7 → 10 → 12 → 15 → 0 → ...**

---

## Components Required

| Component | Description |
|---|---|
| IC 7476 | JK Flip-Flop |
| IC 7408 | AND Gate (2-input) |
| IC 7432 | OR Gate (2-input) |
| Battery (DC) + GND | Power supply |
| Clock Pulse | Shared clock signal (negative edge triggered) |
| Breadboard + Wires | Circuit construction |

---

## Design Process

1. Define present state → next state transitions for the sequence
2. Derive JK input expressions for each flip-flop using the JK truth table
3. Use **4-variable Karnaugh maps** to minimize the Boolean expressions
4. Connect all flip-flops to a **shared clock** (negative-edge triggered)
5. Connect PR and CLR pins to VCC
6. Wire the gates according to the simplified Boolean expressions
7. Add indicator probes to observe outputs

---

## Truth Table

| Present State | | | | Next State | | | |
|---|---|---|---|---|---|---|---|
| **A** | **B** | **C** | **D** | **A** | **B** | **C** | **D** |
| 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 0 | 0 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 0 | 1 | 1 | 0 |
| 0 | 1 | 1 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 1 | 0 | 0 | 1 | 1 | 1 | 1 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |

---

## Derived Boolean Expressions (from K-maps)

```
Ja = Qb · Qc
Ka = Qb · Qc
Jb = Qc
Kb = Qc
Jc = 1
Kc = Qa + Qb'
```

*(Jd and Kd expressions derived similarly from the K-map for flip-flop D)*

---

## Procedure Summary

1. Build the K-maps for all 8 JK inputs (Ja, Ka, Jb, Kb, Jc, Kc, Jd, Kd)
2. Simplify each using a 4-variable K-map
3. Wire the 4 JK flip-flops (IC 7476) with a shared negative-edge clock
4. Add AND (IC 7408) and OR (IC 7432) gates as required by the Boolean expressions
5. Connect PR and CLR to VCC to prevent undefined states
6. Test the counter sequence with indicator probes

---

## Concepts Covered

- JK flip-flop excitation table
- State transition diagrams
- Karnaugh map minimization (4 variables)
- Synchronous vs. asynchronous counter design
- Boolean expression derivation from next-state logic
