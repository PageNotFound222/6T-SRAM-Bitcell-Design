# 6T SRAM Bitcell Design

Design and physical layout of a **6-Transistor (6T) Static Random-Access Memory (SRAM) bitcell** using Cadence Virtuoso and GPDK90 technology.

## Overview

This project focuses on the transistor-level design and physical layout of a conventional 6T SRAM bitcell.

The bitcell consists of two cross-coupled CMOS inverters that store one bit of information and two NMOS access transistors that provide access to the internal storage nodes through complementary bitlines.

## Design Specifications

| Parameter | Description |
|---|---|
| Memory cell | 6T SRAM |
| Technology | GPDK90 |
| Design tool | Cadence Virtuoso |
| Storage elements | 2 cross-coupled inverters |
| Access devices | 2 NMOS transistors |
| Total transistors | 6 |

## Circuit Architecture

The 6T SRAM bitcell consists of:

- **2 PMOS transistors:** Form the pull-up network.
- **2 NMOS transistors:** Form the pull-down network.
- **2 NMOS access transistors:** Connect the internal storage nodes to the bitlines.

The cross-coupled inverters maintain complementary internal storage nodes, Q and Q̅.

### Signal Description

| Signal | Function |
|---|---|
| WL | Word Line; controls access transistors |
| BL | Bit Line |
| BLB | Complementary Bit Line |
| Q | Internal storage node |
| Q̅ | Complementary storage node |
| VDD | Supply voltage |
| VSS | Ground |

## Operating Principles

### 1. Hold Operation
When WL is LOW, both access transistors are OFF. The cross-coupled inverters maintain the previously stored logic state.

### 2. Read Operation
The bitlines are precharged before WL is activated. When WL goes HIGH, the stored data influences the bitline voltages, allowing the stored logic state to be sensed.

### 3. Write Operation
Complementary data is applied to BL and BLB. Activating WL connects the bitlines to the internal storage nodes, allowing the new data to overwrite the previous state.

## Physical Layout

The physical layout was developed in Cadence Virtuoso using the GPDK90 technology library.

The layout implements the two cross-coupled inverters and two access transistors, with routing for WL, BL, BLB, VDD and VSS.

## Tools & Technologies

- Cadence Virtuoso
- GPDK90 Process Design Kit
- CMOS transistor-level design
- VLSI physical layout design

## Verification Status

DRC and LVS verification were attempted using the available Diva/Calibre environment.

However, verification was not successfully completed due to configuration and extraction issues in the PDK verification environment.

**The layout is therefore not claimed to be DRC-clean or LVS-verified.**

## Project Structure

```text
6T-SRAM-Bitcell-Design/
├── README.md
├── docs/
├── schematic/
├── layout/
├── simulation/
└── verification/
```

## Learning Outcomes

- Understanding the architecture of a 6T SRAM bitcell.
- Designing cross-coupled CMOS inverters.
- Understanding SRAM read, write and hold operations.
- Transistor-level physical layout using Cadence Virtuoso.
- Understanding routing and connectivity in CMOS layouts.

---

**Project:** 6T SRAM Bitcell Design  
**EDA Tool:** Cadence Virtuoso  
**Technology:** GPDK90
