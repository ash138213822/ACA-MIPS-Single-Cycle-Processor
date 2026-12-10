# ACA-MIPS-Single-Cycle-Processor

A Verilog HDL implementation of an ACA-MIPS processor using the **Single-Cycle Architecture**, developed as part of the Advanced Computer Architecture course.

## Overview

The goal of this project is to design and implement a 32-bit MIPS-based processor in which each instruction is executed within a single clock cycle.

The processor supports a subset of MIPS instruction set architecture, including arithmetic, logical, memory access, and branch instructions.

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

The processor consists of the following main components:

- Program Counter (PC)
- Instruction Memory
- Register File (32 registers)
- Control Unit
- Arithmetic Logic Unit (ALU)
- Data Memory
- Sign Extension and Zero Extension Units
- Branch Address Calculation Logic

All instructions are executed using a single-cycle datapath.

## Implementation Details

- Hardware description language: Verilog HDL
- Processor architecture: Single Cycle
- Data width: 32 bits
- Register count: 32
- Overflow exceptions for `add`, `sub`, and `addi` are ignored, as specified in the project requirements.

## Verification and Testing

The processor is verified using Verilog testbenches.

The following tests are used:

- **Basic Test:** Verifies the functionality of the supported instructions.
- **ISort Test:** Tests the processor using an integer sorting program.

Simulation results are compared with the expected outputs to verify correct processor behavior.

## Repository Structure

```text
ACA-MIPS-Single-Cycle-Processor/
│
├── src/
│   ├── CPU.v
│   ├── ALU.v
│   ├── ControlUnit.v
│   ├── RegisterFile.v
│   └── ...
│
├── testbench/
│   ├── basic_tb.v
│   └── isort_tb.v
│
├── test_files/
│   ├── basic.hex
│   └── ...
│
└── README.md
```

*Note: The directory structure may vary depending on the final implementation.*

## Tools

- Verilog HDL
- ModelSim / QuestaSim
- MIPS Assembly / MARS (for debugging and verification)

## Learning Outcomes

Through this project, I gained practical experience in:

- Computer architecture and MIPS instruction execution
- Single-cycle datapath design
- Control unit implementation
- ALU design and operation decoding
- Verilog HDL and hardware simulation
- Functional verification using testbenches

## Author

[Amirhossein Ashrafi]

Advanced Computer Architecture Course

