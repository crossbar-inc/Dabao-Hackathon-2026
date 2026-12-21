# bio2rtl

Built by **Shuntaro Ohno**

> Prototype on Baochip first. Generate FPGA/ASIC logic and discrete IC designs from BIO code, and identify suitable MCUs.

[Code](https://github.com/doraneko94/bio2rtl/tree/submission/hackathon-2026) · [Video](https://www.youtube.com/watch?v=G8dgRv0rvxQ)

**Tracks:** BIO I/O engine, Verification, Tooling  
**Chip features:** BIO cores  
**Runs on:** Board and simulator

## The problem

While developing two ASIC designs using BIO, I realized how convenient it was to prototype digital hardware through software and validate its behavior on a physical board.

In conventional hardware development, engineers often have to select a chip before the requirements are fully established. After setting up the development environment and implementing the desired functionality, they may discover that the chip lacks sufficient performance or offers more capabilities than necessary at a cost that makes mass production uneconomical. Switching chips at this stage can require substantial rework.

I built this toolchain to make Baochip the first choice for hardware prototyping, regardless of the final production hardware.

Engineers can start with Baochip’s flexible BIO engine, refine their requirements through experimentation, and validate their designs on real hardware. Once the requirements are clear, they can select an appropriate FPGA, microcontroller, discrete IC solution, or ASIC based on performance and cost.

bio2rtl and bio2spec support this transition, reducing the need to commit to a specific chip early in development.

## What it does

In conventional digital hardware development, engineers often have to select a chip before the functional and performance requirements are fully established. If the selected chip turns out to be too slow, insufficient, or too expensive, changing the hardware can require substantial redesign.

My project proposes a different development workflow: prototype on Baochip first, and select the most suitable production hardware after the requirements have been established and validated on real hardware.

Before the hackathon, I developed bio2rtl as a tool for designing digital ASICs using BIO programs. I wrote and simulated programs using bio-sim, tested them on Dabao, and converted their disassembly listings into TR-1um standard-cell circuits. Using this workflow, I completed the layouts of a clock divider and an I2C GPIO expander and placed fabrication orders using Tokai Rika's 1 ?m CMOS process through the open-source silicon ecosystem supported by ISHI-KAI and OpenSUSI.

This experience showed me how convenient BIO is for hardware prototyping.

During the hackathon, I extended bio2rtl to generate synthesizable SystemVerilog for FPGAs and developed bio2spec. By analyzing BIO machine code, bio2spec extracts functional building blocks, maps them to commercially available discrete ICs, and identifies microcontroller candidates based on estimated hardware and processing requirements.

I demonstrated this workflow using an 8-bit counter with a capture register and a serial-input pulse-density modulator. Both were tested on Dabao, an FPGA, and discrete IC circuits.

These capabilities share a common foundation: reconstructing circuit behavior from BIO programs using knowledge derived from the published BIO RTL.

My next goal is to expand the range of supported functions and improve performance estimation and timing verification across target devices.

Ultimately, I want to establish Baochip as the go-to platform for initial digital hardware prototyping.

## How it's made

Before the hackathon, bio2rtl was a Python-based tool that converted BIO programs into TR-1um standard-cell circuits for ASIC development. The clock divider and I2C GPIO expander designs had already been laid out and submitted for fabrication.

During the hackathon, I transformed bio2rtl from an ASIC design tool into a broader hardware prototyping and migration toolchain.

I accomplished the following:

- Ported bio2rtl from Python to Rust to accelerate analysis and circuit generation.  
- Added synthesizable, vendor-independent SystemVerilog generation, enabling BIO functions to be implemented on FPGAs.  
- Developed bio2spec to extract functional building blocks and hardware requirements from BIO machine code.  
- Implemented discrete IC mapping, including component selection and pin-level wiring diagrams.  
- Implemented microcontroller candidate selection based on estimated processing performance, GPIO requirements, and available hardware resources.  
- Validated generated circuits against the official RTL-based BIO simulator and performed formal verification of supported circuit behavior.  
- Developed and tested two hardware demonstrations across Dabao, an ULX3S FPGA, and discrete IC circuits.

The main achievement of the hackathon is a unified development workflow that starts with BIO-based prototyping and supports migration to hardware suited to the final product's performance and cost requirements.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
