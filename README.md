# 6T SRAM Cell Design using LTspice

## 1. Introduction

Static Random-Access Memory (SRAM) is a type of semiconductor memory used to store digital data. It is called *static* because it retains stored information as long as power is supplied, without requiring periodic refreshing.

SRAM is widely used in:
- CPU cache memories (L1, L2 and L3)
- Register files
- Microprocessors and microcontrollers
- High-speed memory circuits
- Digital integrated circuits

Unlike DRAM, which stores data using capacitors and requires periodic refreshing, SRAM stores data using a bistable circuit made from transistors.

## 2. What is a 6T SRAM Cell?

A conventional 6T SRAM cell consists of six MOS transistors:

- **2 PMOS transistors:** Form the pull-up network.
- **2 NMOS transistors:** Form the pull-down network.
- **2 NMOS access transistors:** Connect the internal storage nodes to the bitlines during access.

The four transistors in the central storage circuit form two cross-coupled CMOS inverters. These inverters are connected in a feedback configuration, allowing the cell to retain one of two stable logic states.

The two internal storage nodes are:
- **Q:** Stores the data bit.
- **QB:** Stores the complementary data bit.

For a valid stored state:

- When Q = 1, QB = 0.
- When Q = 0, QB = 1.

The access transistors are controlled by the Word Line (WL). When WL is enabled, the internal storage nodes are connected to the bitlines (BL and BLB), allowing data access.

## 3. Working Principle

A 6T SRAM cell supports three fundamental operations:

### A. Hold Operation

When the Word Line is LOW, both access transistors remain OFF. The cross-coupled inverters maintain the previously stored logic state through positive feedback.

### B. Write Operation

To write data, complementary values are applied to the bitlines.

For example:
- To write logic 1: BL = 1 and BLB = 0.
- To write logic 0: BL = 0 and BLB = 1.

When the Word Line becomes HIGH, the access transistors turn ON and allow the bitlines to influence the internal storage nodes. The cross-coupled inverters settle into the new stable state.

### C. Read Operation

During a conventional read operation, both bitlines are precharged, generally to VDD. When the Word Line is enabled, the stored state causes a small voltage difference to develop between the bitlines. A sense amplifier detects this difference to determine the stored data.

**Note:** This project focuses on the transistor-level cell implementation and transient behaviour of the storage nodes. A separate precharge and sense-amplifier-based read circuit has not been implemented.

## 4. Project Objective

The objective of this project is to design and simulate a conventional 6T SRAM bitcell at the transistor level using LTspice.

The implementation aims to understand:
- The transistor-level architecture of SRAM.
- The operation of cross-coupled CMOS inverters.
- The role of access transistors and Word Line control.
- Complementary data storage at Q and QB.
- The transient response of the SRAM cell under changing input conditions.

## 5. Circuit Implementation

The SRAM bitcell was designed using LTspice with six MOSFETs.

| Component | Function |
|---|---|
| M5, M6 | PMOS pull-up transistors |
| M1, M2 | NMOS pull-down transistors |
| M3, M4 | NMOS access transistors |
| Q, QB | Complementary storage nodes |
| LEFT, RIGHT | Complementary bitline input signals |
| WORD, WORD1 | Access control signals |
| VDD | 3.3 V supply |

### Simulation Parameters

- Simulation tool: LTspice
- SRAM architecture: Conventional 6T SRAM
- Supply voltage: 3.3 V
- MOSFET models: NMOS and PMOS, Level 49
- Transient analysis: 100 µs
- Storage-node capacitances: 10 fF each

### Circuit Schematic

![6T SRAM Circuit Schematic](sram_schematic.png)

*Figure 1: Transistor-level implementation of the 6T SRAM cell in LTspice.*

## 6. Simulation and Waveform Analysis

Transient analysis was performed to observe the response of the SRAM cell under changing input conditions.

The input signals were configured using pulse voltage sources. Complementary input signals were generated to drive the bitline inputs, while the access control signals enabled the cell during selected time intervals.

The output waveforms were examined to understand the behaviour of the internal storage nodes.

### Observations

1. The Q and QB nodes exhibit complementary logic behaviour.
2. When Q is HIGH, QB is LOW, and vice versa.
3. The internal storage state changes in response to the applied input and access-control signals.
4. The complementary storage-node behaviour demonstrates the bistable operation of the cross-coupled inverter structure.

### Simulated Waveforms

![6T SRAM Simulation Waveforms](sram_waveforms.png)

*Figure 2: Transient simulation waveforms showing input signals, storage-node responses and the 3.3 V supply.*

## 7. Key Learnings

Through this project, I explored:

- Transistor-level design of a CMOS memory cell.
- Cross-coupled inverter operation and positive feedback.
- The role of PMOS and NMOS transistors in CMOS circuits.
- Word Line and bitline control in SRAM.
- Transient simulation and waveform analysis using LTspice.
- Complementary data storage and state transitions.

## 8. Future Improvements

The project can be extended with:

- Implementation and verification of a complete read operation.
- Precharge and equalization circuitry.
- Sense amplifier design.
- Static Noise Margin (SNM) analysis using butterfly curves.
- Write margin analysis.
- Read/write delay and power analysis.
- Parametric analysis of transistor sizing.

## 9. Tools and Technologies

- **LTspice** – Schematic design and circuit simulation.
- **CMOS Technology** – NMOS and PMOS transistor-level implementation.
- **Transient Analysis** – Time-domain simulation and waveform interpretation.

## 10. Conclusion

This project explores the design and transient simulation of a conventional 6T SRAM bitcell using LTspice.

By implementing two cross-coupled CMOS inverters and two access transistors, the circuit demonstrates the fundamental architecture of SRAM and the complementary behaviour of its internal storage nodes.

The project provided practical exposure to CMOS transistor-level circuit design, memory-cell operation and SPICE-based simulation.

---

**Project Status:** Transistor-level schematic and transient simulation completed. Read circuitry, SNM and further memory-characterization analyses are planned as future extensions.
