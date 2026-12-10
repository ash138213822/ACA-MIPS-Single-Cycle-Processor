# ACA-MIPS Single-Cycle Processor

A 32-bit ACA-MIPS processor implemented using Verilog HDL and Single-Cycle Architecture.

This project was developed as part of the Advanced Computer Architecture course.

## Overview

The objective of this project is to design and implement a single-cycle MIPS processor capable of executing a subset of MIPS instructions.

Each instruction is executed within a single clock cycle.

## Supported Instructions

### R-Type Instructions
- `add`, `sub`
- `addu`, `subu`
- `and`, `or`, `xor`, `nor`
- `slt`, `sltu`

### I-Type Instructions
- `addi`, `addiu`
- `slti`, `sltiu`
- `andi`, `ori`, `xori`
- `lui`
- `beq`, `bne`
- `lw`, `sw`

## Architecture

The processor includes the following components:

- Program Counter (PC)
- Instruction Memory
- Register File (32 registers)
- Control Logic Unit
- Arithmetic Logic Unit (ALU)
- Data Memory
- Immediate Extension Logic
- Branch Address Calculation Logic

## Implementation

- **HDL:** Verilog
- **Architecture:** Single Cycle
- **Data Width:** 32 bits
- **Register Count:** 32
- **Simulation Tool:** ModelSim / QuestaSim

Overflow exceptions for `add`, `sub`, and `addi` are ignored according to the project specifications.

## Repository Structure

```text
ACA-MIPS-Single-Cycle-Processor/
│
├── src/
│   ├── single_cycle_mips.v
│   └── building_blocks.v
│
├── testbench/
│   ├── single_cycle_mips__tb_basic.v
│   └── single_cycle_mips__tb_isort.v
│
├── test_files/
│   ├── basic.hex
│   ├── isort32.hex
│   └── exp_sorted_numbers.hex
│
└── README.md
```

## Verification

The processor verification is based on two simulation testbenches provided with the course materials.

### 1. Basic Test
Tests the supported instructions and checks the corresponding results in Data Memory.

### 2. ISort Test
Uses an integer sorting program to verify instruction execution, memory operations, branch instructions, and overall processor functionality.

## Project Contribution

The main `single_cycle_mips` processor module was implemented and modified by me using the course-provided starter template.

Supporting modules, including `async_mem` and `reg_file`, as well as the supplied testbenches, were provided by the course teaching staff.

Unmodified course-provided materials remain credited to their original source.

## Learning Outcomes

- Understanding MIPS instruction execution
- Designing a single-cycle datapath
- Implementing control logic
- Working with Verilog HDL
- Functional verification using simulation testbenches
- Debugging hardware designs using ModelSim

## Author

Amirhossein Ashrafi

Advanced Computer Architecture Course
