# RISC-V Architecture Implementation & Exploration

This repository documents my structured exploration and hands-on implementation of the RISC-V Instruction Set Architecture (ISA), compilation workflow, instruction encoding, simulation, and hardware-level verification.

The work was completed during a RISC-V workshop session conducted by Mr. Kunal Ghosh (Co-Founder, VSD), where I implemented and analyzed various aspects of RISC-V using open-source toolchains and the VSDSquadron Mini platform.

This repository reflects my practical understanding of RISC-V fundamentals and embedded system concepts.

---

## 👤 Author

**Name:** Vaishak D Karkera  
**College:** Sahyadri College of Engineering and Management, Mangaluru  
**Branch:** Electronics and Communication Engineering  
**Email:** vaishak3366@gmail.com  
**LinkedIn:** https://www.linkedin.com/in/vaishak-d-karkera-49b6ba292  

---

# 📘 Task 1 – C Compilation & Assembly Analysis

In this task, I compiled C programs using:

- Native GCC compiler  
- RISC-V GCC cross-compiler  

I analyzed the generated assembly output and compared the effect of optimization levels:

- `-O1`
- `-Ofast`

### Key Learnings:
- Stack frame setup and teardown
- Register allocation behavior
- Instruction count differences
- Mapping high-level C constructs to assembly instructions

<details>
  <summary>View Screenshots</summary>

![C Code compiled on gcc Compiler](https://github.com/user-attachments/assets/bd8429ec-23df-4fa4-9ca7-788d9e5befa7)

![C Code compiled on riscv gcc Compiler](https://github.com/user-attachments/assets/8d30a9e8-ff7f-4d84-88ce-7f7bf6364a15)

![Objdump using -O1 format](https://github.com/user-attachments/assets/de0dfade-b114-4417-a3c5-ca6e793e1961)

![Objdump using -Ofast format](https://github.com/user-attachments/assets/4a0f67a8-af2b-436a-91a5-c1b3fab28aa5)

</details>

---

# 📘 Task 2 – RISC-V Simulation using Spike

Using the Spike RISC-V simulator, I performed instruction-level execution and debugging.

### Observations:
- Step-by-step instruction execution
- Register value tracking
- Program counter updates
- Optimization impact on execution flow

<details>
  <summary>View Simulation Screenshots</summary>

![Debugging in -O1](https://github.com/user-attachments/assets/ff05cc31-cb15-4532-bff6-a316e5f23cc1)

![Debugging in Ofast](https://github.com/user-attachments/assets/7cb3355e-e048-4d71-b4ee-3cf634b47b2c)

![Spike Simulation](https://github.com/user-attachments/assets/bc55c580-9bf2-45f5-be19-8a8468126369)

</details>

---

# 📘 Task 3 – Instruction Encoding & Format Analysis

I manually analyzed multiple RISC-V instructions including:

- ADDI
- ADDIW
- SD / LD
- LUI
- JAL / JALR
- Branch instructions

For each instruction, I studied:

- Opcode
- Immediate field encoding
- Register fields
- Instruction format types (R, I, S, B, U, J)

This strengthened my understanding of how assembly instructions are encoded into machine-level binary format.

---

# 📘 Task 4 – RTL Functional Simulation

Using:

- Icarus Verilog (iverilog)
- GTKWave  

I simulated a 32-bit RISC-V core and verified instruction behavior at RTL level.

### Instructions Verified:
- add
- sub
- and
- or
- xor
- slt
- addi
- beq
- lw / sw

### Key Learnings:
- Datapath behavior
- Control signal generation
- Waveform interpretation
- Hardware-level execution flow

---

# 📘 Task 5 – Mini Project: 2-Bit Comparator using VSDSquadron Mini

## Project Overview

As part of the workshop, I implemented a 2-bit comparator using the VSDSquadron Mini development board.

### Hardware Used:
- VSDSquadron Mini
- LEDs
- Resistors
- Push buttons
- Breadboard & jumper wires

### Working Principle:

- Two 2-bit binary inputs are provided via GPIO pins.
- Comparator logic determines:
  - A > B
  - A < B
  - A = B
- Output is indicated using LEDs.

### What I Learned:
- GPIO configuration
- Embedded C programming
- Digital comparator logic
- Hardware-software interaction

---

# 📘 Task 6 – Demonstration & Code

This section includes:
- Implementation code
- Hardware demonstration
- Validation of comparator logic

---

## 📜 Certificate of Completion

Successfully completed the 6-week RISC-V program and developed a 2-bit comparator project using the VSDSquadron Mini platform.

![Certificate](certificate/riscv-certificate.png)

---

# 🎯 Overall Learning Outcome

Through this implementation, I gained practical exposure to:

- RISC-V ISA fundamentals
- Assembly-level debugging
- GCC toolchain workflow
- Spike simulation
- RTL functional verification
- Embedded hardware interfacing

This repository represents my structured and practical learning journey in RISC-V architecture and system-level design concepts.
