# AEGIS-BIO: Verified Fail-Closed I/O Security Engine

Built by **JONGWON BAEK**

> Fail-closed UART/SPI security on BaoChip BIO, blocking unauthorized peripheral transactions with reproducible verification.

[Code](https://github.com/surfclaw/aegis-bio-hackathon) · [Video](https://youtu.be/CwMA5fSf-0c) · [Write-up](https://github.com/surfclaw/aegis-bio-hackathon/blob/main/README.md)

**Tracks:** BIO I/O engine  
**Chip features:** BIO cores  
**Runs on:** Simulator

## The problem

I believe increasingly complex and autonomous embedded systems raise an important security question:

Can a system enforce explicit communication policies at the hardware I/O boundary before unauthorized transactions reach external devices?

Embedded devices often depend on software to determine which peripheral operations are permitted. Software defects, unexpected behavior, or unauthorized requests can therefore create security risks at the interfaces connecting a system to external components.

AEGIS-BIO explores whether BaoChip's programmable BIO cores can provide an additional hardware-level enforcement boundary. The objective is to prevent prohibited peripheral transactions before they occur, rather than relying exclusively on software decisions or detecting unauthorized activity afterward.

Potential users include embedded security engineers, robotics developers, industrial equipment manufacturers, IoT developers, secure SoC designers, and semiconductor IP developers.

I find this direction particularly interesting because the increasing autonomy of software and AI-enabled systems makes reliable enforcement of explicit hardware communication policies an important research opportunity.

I am an independent researcher from South Korea without a conventional computer science or semiconductor engineering background. I currently work two jobs and have limited access to specialized research facilities.

BaoChip's openness gave me an extraordinary opportunity to investigate a genuine hardware security problem without requiring an expensive semiconductor laboratory.

I wanted to go beyond a conventional UART or SPI demonstration. I wanted to understand whether security enforcement could be implemented at the BIO boundary and whether its intended behavior could be rigorously and independently verified.

Discovering and correcting the clock-counter wrap defect was especially meaningful. It reinforced the difference between making a system work and establishing why it works reliably.

My long-term ambition is to establish a semiconductor IP company focused on rigorously verified and reusable technologies.

I hope AEGIS-BIO can become a starting point for continued research into hardware-assisted security, trustworthy embedded systems, and reusable semiconductor IP within the BaoChip ecosystem.

I am sincerely grateful to BaoChip and CrossBar for making this opportunity accessible to independent researchers like myself, and I look forward to receiving technical feedback from the judging panel.

## What it does

Security-sensitive embedded systems must communicate with external peripherals without allowing unauthorized or unintended transactions to cross their trust boundaries.

As embedded and AI-enabled systems become increasingly autonomous, hardware-level enforcement of explicit communication policies could provide an important additional layer of protection.

AEGIS-BIO investigates this possibility using BaoChip's programmable BIO cores. Rather than treating programmable I/O solely as a communication engine, it introduces a fail-closed security architecture designed to reject unauthorized UART/SPI transactions before prohibited peripheral data-pin activity occurs.

The architecture combines dedicated UART and SPI workers, Sentinel monitoring, multicore communication, FIFO-based transaction processing, request validation, cancellation, timeout protection, and controlled recovery.

During development, AEGIS-BIO also uncovered a firmware defect associated with the BIO's 30-bit clock counter. Transactions could experience delays across the approximately 15.3-second wrap boundary under the simulator's 70 MHz configuration. The defect was reproduced, corrected, and investigated through boundary tests and regression verification.

The project achieved 25 passing demonstration scenarios, 1,851,510 automated test inputs and executions, a separate 200,000-vector differential comparison with zero observed divergence, and 97.76% measured firmware line coverage. Supporting evidence includes formal verification, symbolic execution, mutation testing, concurrency model checking, and supplementary ASIC block-level DRC and LVS results.

Potential users include embedded security engineers, industrial and robotics developers, secure SoC designers, and semiconductor IP developers.

BaoChip's open architecture and accessible simulation ecosystem made this research possible.

The current demonstration runs in BIO-sim. Future development will focus on physical Dabao validation, stronger implementation-level verification, additional peripheral protocols, and reusable hardware security IP.

## How it's made

AEGIS-BIO was developed specifically for this hackathon. I did not enter with a previously completed AEGIS-BIO product.

My original contributions developed during the hackathon include:

### Security architecture and implementation

- A fail-closed UART/SPI transaction policy engine.  
- Explicit request authorization and validation.  
- Dedicated UART and SPI worker firmware.  
- Sentinel monitoring and multicore communication.  
- FIFO transaction management, cancellation, timeout handling, and controlled recovery.  
- Custom RTL policy modules and independent reference implementations.  
- A four-core simulation configuration, including a dedicated heartbeat function.

### Functional and adversarial verification

- 25 passing judge-demo scenarios, including one hash-verified reused result.  
- 1,851,510 automated test inputs and executions, including negative controls.  
- A separate 200,000-vector differential comparison with zero observed divergence.  
- 97.76% measured firmware line coverage.  
- RTL line coverage of 94.3% and toggle coverage of 75.5%.  
- Detection of 176 out of 199 mutants in the frozen sample.  
- Additional investigation of surviving mutants.

### Defect discovery and correction

I discovered and reproduced a firmware defect associated with the BIO's 30-bit clock counter wrap boundary.

The corrected implementation was investigated through boundary testing, regression testing, formal timer checks, and seeded counter scenarios.

### Formal and independent verification

- 18 successfully checked Lean 4 specification lemmas.  
- Eight local Hardcaml Verify policy contracts.  
- Combinational equivalence over a 96-bit input space between Hardcaml-generated RTL and an independent Verilog policy reference model.  
- ABC PDR, CBMC, KLEE, cvc5, and Bitwuzla verification.  
- SPIN and TLA+/TLC concurrency and lifecycle verification.  
- Deliberately defective negative controls and counterexample investigation.

### Engineering and implementation exploration

- Custom architecture-specific security analysis rules.  
- Automated fuzzing, differential testing, mutation testing, and static analysis infrastructure.  
- A measured 42.9% reduction in peak verification-host memory usage using SPIN compression, with a corresponding reduction in exploration throughput.  
- Experimental ECP5 implementation without physical FPGA testing.  
- Supplementary IHP SG13G2 ASIC block implementation with block-level DRC and LVS passes.

The supplementary implementation experiments do not constitute physical silicon validation or tape-out certification.

### Existing technologies

The project builds upon existing open-source technologies, including BaoChip, BIO-sim, Pavona, Hardcaml, and the verification and implementation tools documented in the repository.

My original contribution is the AEGIS-BIO-specific security architecture, firmware, policy implementation, integration, verification models, defect-correction engineering, and reproducible evidence framework developed during this hackathon.

The submitted implementation and selected verification evidence are available under the Apache-2.0 license.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
