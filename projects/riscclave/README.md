# RiscClave

Built by **Akash Dubey**

> A RISC-V hardware security enclave exploring protected developer credentials and an isolated security boundary for untrusted software.

[Code](https://github.com/Akash6222/riscclave)

**Tracks:** Verification, Countermeasures, Tooling, Other  
**Chip features:** Other  
**Runs on:** Board

## The problem

Developer machines increasingly run software that can access source code, configuration files, credentials, and other sensitive resources. This includes build tools, automation scripts, and autonomous agents. A mistake or compromised process can expose credentials that should never have been accessible to it.

I wanted to explore whether a small, dedicated hardware device could provide a stronger security boundary for developer credentials and sensitive operations.

RiscClave is an attempt to move some of that trust away from the general-purpose operating system and into a separate hardware platform. The idea is to make sensitive operations available through an explicitly controlled interface rather than allowing every host-side application to handle private credentials directly.

Potential users include developers, infrastructure engineers, security researchers, and teams working with automated development agents or CI/CD systems.

What makes the project exciting to me is the opportunity to work across the entire stack: RISC-V firmware, hardware security, Linux integration, communication protocols, and application-level tooling. It is also an opportunity to investigate the practical challenges of building a hardware-backed security system rather than stopping at a software prototype.

There is still a lot to validate on the physical device, which makes the project an ongoing engineering challenge.

## What it does

RiscClave is an experimental hardware security project built around the Baochip-1x RISC-V platform. It explores how a dedicated hardware device can help protect sensitive developer credentials and provide a security boundary between a Linux system and software that should not automatically be trusted.

The project focuses on three areas: credential protection, AI-agent security, and hardware-controlled interactions.

The signing component is designed to keep sensitive SSH and Git signing credentials away from ordinary host-side processes. Instead of exposing private key material to applications, the intended architecture places sensitive operations behind a controlled device interface.

The AI-agent security component explores detecting attempts by automated tools to access sensitive files, including environment files and credentials. The goal is to introduce a hardware-backed security boundary rather than relying entirely on host-side application permissions.

The firmware is written in C/C++, with host-side Linux components communicating with the device over USB through a defined protocol. The repository also includes protocol implementations, diagnostic utilities, and automated tests.

The current work has established the firmware architecture, communication protocol, host-side components, and build pipeline. However, production cryptographic operations, hardware-backed key provisioning, and physical device enforcement still require validation.

The next goal is to complete a safe programming and recovery workflow, validate the Baochip hardware interfaces, and move the security components from experimental implementations toward verified hardware-backed functionality.

## How it's made

The work focused on the C/C++ firmware, host-device communication protocol, security policy handling, and verification infrastructure. I also worked on firmware identity binding, policy initialization, and device-status fingerprint validation to ensure that the host and firmware do not silently rely on stale or invalid identity information.

The project already had its broader architecture and initial software components before the hackathon. The newer work strengthened the protocol and firmware integration, expanded automated test coverage, and improved the build and verification process.

A significant part of the work also involved investigating the Baochip programming and recovery architecture, particularly the relationship between custom bare-metal firmware, boot1, and the vendor's Xous ecosystem.

The hardware validation and production cryptographic integration remain ongoing rather than being presented as completed hackathon achievements.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
