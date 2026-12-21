# TRUSTPRINT

Built by **Sarang Chaudhari**

> TRUSTPRINT is a hardware security and silicon trust-verification platform that combines BIO interface analysis, waveform verification, memory-isolation testing, physical board telemetry, and cryptographically signed evidence.

[Code](https://github.com/sarangchaudhari635-oss/TRUSTPRINT)

**Tracks:** BIO, I/O engine, Verification, Countermeasures, Xous · Rust OS, Tooling  
**Chip features:** BIO / I/O engine: SystemVerilog interface and register analysis, with waveform analysis and timing verification.
Baochip board telemetry: Serial communication with the physical Dabao board to collect board-reported information and audit data.
Xous / Rust OS: Xous-related memory protection and isolation research, currently represented through a host-side Sv32 software model.
Cryptographic evidence: Ed25519 signing and SHA-512 hashing to protect the integrity of generated verification evidence.
The current implementation does not claim direct physical access to every silicon block. Some components are software models or simulations.  
**Runs on:** Board

## The problem

Open-source silicon offers transparency, but transparency alone does not guarantee that hardware behaves as expected or that verification results can be trusted.

I wanted to explore how different forms of hardware and software verification could be brought together into one reproducible workflow.

TRUSTPRINT aims to make verification evidence easier to inspect, reproduce, and cryptographically validate while clearly distinguishing simulated results from actual hardware observations.

## What it does

**TRUSTPRINT** is a hardware security and silicon trust-verification platform built around the Baochip Dabao development board and the Xous operating system (Rust).

The project aims to strengthen trust in open-source silicon by combining hardware interface analysis, I/O verification, cryptographic evidence, and software-level isolation checks into a unified verification workflow.

TRUSTPRINT includes a SystemVerilog register and interface parser, BIO waveform analysis, physical board telemetry collection, an IRIS die-inspection demonstration, and a host-side Sv32 memory protection model. It also generates cryptographically signed evidence bundles using canonical JSON, SHA-512, and Ed25519, allowing verification of artifact integrity and signer authenticity.

The current implementation combines tested Rust components, software simulations, demonstrations, and physical telemetry from a Dabao board. It is designed to evolve toward hardware-rooted attestation, real physical signal measurements, on-device Xous isolation testing, and deeper silicon-level verification.

Our goal is to make hardware security evidence more reproducible, inspectable, and verifiable, while clearly distinguishing simulated results from measurements obtained on actual hardware.

## How it's made

I developed a modular Rust workspace containing:  
A SystemVerilog parser for extracting BIO module interfaces, ports, and register information.  
BIO waveform analysis for checking clock period, jitter, and timing characteristics.  
A serial telemetry tool for communicating with the physical Dabao board.  
An IRIS die-inspection demonstration using synthetic landmark data and affine alignment.  
An Sv32 memory-protection model to test access permissions and non-executable memory enforcement.  
A cryptographically signed evidence-bundle system using canonical JSON, SHA-512, and Ed25519.  
A command-line workflow to run the verification pipeline and generate reports.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
