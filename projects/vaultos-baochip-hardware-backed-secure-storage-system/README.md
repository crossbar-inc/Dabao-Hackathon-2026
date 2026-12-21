# VaultOS – Baochip Hardware-Backed Secure Storage System

Built by **Pavani, Jayant Acharya** (kramer's_kodes)

> A Baochip-powered secure vault combining hardware cryptography, authenticated storage, tamper detection, and recovery.

[Code](https://github.com/Pavani3001/Dabao) · [Video](https://youtu.be/0hfPGX0yc64)

**Tracks:** Verification, Countermeasures, Tooling, Other  
**Chip features:** Crypto / Signing, Other  
**Runs on:** Board

## The problem

I built VaultOS because I wanted to create something practical with the Baochip instead of just experimenting with individual hardware examples. My goal was to develop a secure-storage firmware system that could protect data stored on an embedded device.

**What I actually built is the VaultOS firmware and its security architecture.** I implemented a custom VOSP/2 USB command interface, AES-256 encryption, HMAC-SHA256 authentication, HKDF-based key derivation and key separation, encrypted record handling, session locking, tamper detection, and recovery logic. I also integrated these components into one firmware application, built host-side provisioning tools, and developed a test suite to verify how the system behaves.

This addresses a real problem in embedded systems: sensitive information can be exposed or modified if devices do not have proper encryption, integrity checks, and access control. VaultOS is designed to provide these protections through the Baochip's hardware cryptographic capabilities.

Potential users include IoT developers, embedded-system engineers, and hardware security researchers who need a foundation for protecting device data, credentials, and configurations.

What makes this project exciting to me is that I designed and brought multiple security components together into firmware running on a physical Baochip. I tested the cryptographic operations on the actual hardware rather than relying only on simulation. Physical RRAM write persistence and power-loss recovery are still pending validation, but this project gave me the opportunity to build and test a complete security-focused embedded prototype from the ground up.

## What it does

VaultOS is a hardware-backed secure storage prototype built for the Baochip platform. It addresses the problem of protecting sensitive data stored on embedded devices, where ordinary storage can expose information to tampering, unauthorized access, or insecure key handling.

VaultOS uses AES-256 encryption with HMAC-SHA256 authentication to protect stored records. HKDF-SHA256 derives separate encryption, authentication, and key-check keys from a master secret. Its encrypt-then-MAC design authenticates ciphertext before decryption, while metadata binding and integrity checks help detect tampering. The firmware also implements session locking, recovery states, and a USB CDC command interface using the VOSP/2 protocol.

The system connects the Baochip's internal resources to a practical secure-storage architecture. Cryptographic functionality has been physically tested on the target, including AES-256, SHA-256, HMAC-SHA256, HMAC-SHA512, and HKDF-SHA256 known-answer tests. Record round-trips from zero bytes to 65,536 bytes, tamper rejection, key separation, locking, and functional TRNG generation have also been demonstrated. Host testing has produced 345 passing results with no failures.

VaultOS firmware currently runs on the Baochip and communicates through USB CDC. Its software implementation, recovery logic, protocol handling, and cryptographic test coverage are substantially complete.

The next development phase focuses on validating physical RRAM write/readback, persistence across reboot, interrupted-write behavior, and recovery. We also plan to build a live web dashboard for device monitoring, cryptographic test results, and diagnostics, alongside improving silicon-specific integration and publishing reproducible build instructions.

VaultOS aims to demonstrate how Baochip hardware can support a practical, verifiable secure-storage platform. Physical RRAM persistence and production-level security are not yet validated, and real-secret use remains disabled.

## How it's made

During the hackathon, I developed  VaultOS, a Baochip-based secure-storage firmware prototype, building on the existing Baochip SDK and hardware examples.

The new work includes a VOSP/2 USB CDC command interface, an authenticated storage architecture using AES-256-CTR and HMAC-SHA256, HKDF-based key derivation and key separation, session locking, tamper detection, and recovery logic. I also integrated these components into the VaultOS firmware and created host-side tests and provisioning tools.

I validated the cryptographic functionality on the physical Baochip, including AES, SHA-256, HMAC, HKDF, record encryption/decryption, tamper rejection, and functional TRNG generation. The host test suite also produced 345 passing results.

The Baochip SDK and existing hardware examples were the starting point; the VaultOS architecture, firmware integration, protocol, storage-security logic, recovery mechanisms, and test coverage are the new contributions. Physical RRAM write persistence and power-loss recovery are still pending validation, so I am not claiming those as completed.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
