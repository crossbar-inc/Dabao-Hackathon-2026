# PALIMPSEST

Built by **Mohammad Moiz Mohammad Yusuf Mulla**

> An artificial ecosystem where silicon constraints shape the survival, mutation, and evolution of digital organisms.

[Code](https://github.com/M0izz/PALIMPSEST) · [Video](https://drive.google.com/file/d/1szLCvbUziIeuualQb7eY0Ivr1zKc6rwC/view?usp=sharing)

**Tracks:** BIO I/O engine, Verification, Tooling, Other  
**Chip features:** BIO cores, Other  
**Runs on:** Board and simulator

## The problem

Whilst the majority of artificial life is currently simulated within computer software, the hardware is generally utilised as a passive medium. We wished to consider whether the hardware could be used as an active component in the evolutionary process.

PALIMPSEST aims to determine how factors including memory, processing, power and storage can impact the survival, reproduction and evolution of digital life. It bridges the gap between simulated and real-world evolutionary processes, by enabling the computer hardware to impact upon these processes.

Users may include artificial life and evolutionary computation scientists, embedded systems engineers and those studying alternative forms of computing. PALIMPSEST can then be used to analyse aspects such as population behaviour, genetic variation and resource rivalry and to determine how various computer hardware limitations can impact evolution. This can all be analysed in a repeatable manner.

We selected the Baochip as it provides a fascinating hardware basis for our work. It comprises an RV32 processor, on-chip memory, ReRAM and application specific hardware. In the future we aim to shift from a software based simulation to true on-chip execution, so that hardware limitations can impact upon the system.

We are enthusiastic about the prospect of establishing an artificial ecosystem which, rather than simply simulating life under hardware limitations, can genuinely feel these restrictions. PALIMPSEST is our endeavour to analyse this interaction, using both empirical analysis and a hardware-aware runtime environment.

## What it does

PALIMPSEST executes natively on the Baochip’s VexRiscv RV32 micro-processor. On-chip SRAM will be used to store live system information (for PALIMPSEST’s ‘ecosystem’), while ReRAM is used to store long-term system (checkpoint) data together with a record of system evolution. External environmental monitoring and device interaction can be further extended through the BIO add-on module. PALIMPSEST is currently under development and being tested using the RV32 environment together with the BaochipRig simulation platform. Physical implementation is yet to be realised.

## How it's made

We created PALIMPSEST an artificial life system which runs on the Baochip. Our system enables digital ‘life’ to evolve including features such as limited memory, reproduction and competition for resources. We also commenced work to transfer PALIMPSEST to a self-contained C99 system which runs on the Baochip (RV32).

Our novel C version provides static memory for both the system and digital life. It also provides a pseudo random number generator (PCG32) and a limited mutation facility. We successfully matched Python and C code for 16 test cases relating to mutations. Further, we completed 140 basic, 35 system and 29 C mutation tests to verify correct operation.

We explored the Baochip including its Software Development Kit, memory and secure firmware to define a route for running PALIMPSEST natively on the Baochip using SRAM, ReRAM and hardware based random number generation.

Building on existing tools and our original Python system, during this hackathon we created the C system, cross-checking facilities and explored the Baochip for native system support. Running on actual boards is to be pursued in future.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
