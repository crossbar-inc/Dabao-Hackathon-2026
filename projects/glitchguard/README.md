# GlitchGuard

Built by **Sarang Chaudhari**

> An open-silicon security framework for observing, analysing, and responding to hardware faults on Baochip-powered systems.

[Code](https://github.com/sarangchaudhari635-oss/GlitchGuard.git) · [Write-up](https://github.com/sarangchaudhari635-oss/GlitchGuard/blob/main/GLITCHGUARD_Research_Report.pdf)

**Tracks:** Verification, Countermeasures, Xous (Rust OS), Tooling, Other  
**Chip features:** MMU / Xous  
**Runs on:** Board and simulator

## The problem

GlitchGuard is a hardware-security research project built around the Dabao development board and Baochip-1x, using the Xous operating system and Rust.

I started this project to explore how physical disturbances and hardware faults can affect embedded systems and potentially compromise their security and reliability.

The goal is to investigate fault detection, clock irregularities, voltage instability, unexpected hardware behavior, and defensive responses. It combines hardware monitoring research with software-based fault-injection simulations and anomaly detection.

Ultimately, I want to develop a practical research platform for understanding hardware fault behavior and exploring ways to make embedded systems more resilient.

## What it does

GLITCHGUARD is an open-silicon hardware security monitoring and fault-analysis framework built around the CrossBar Dabao development board and Baochip-1x platform.

Hardware fault injection attacks, including voltage glitches, clock manipulation, electromagnetic interference, and memory corruption, can disrupt execution and compromise embedded systems. Detecting and analysing these events requires visibility across hardware, firmware, operating-system, and host layers.

GLITCHGUARD addresses this through a modular Rust-based architecture integrated with the Xous ecosystem. It combines hardware-observation abstractions, an event-processing engine, integrity verification, and a recovery state machine. A Python/FastAPI host service handles serial communication, event processing, and data persistence, while a React dashboard provides a unified interface for monitoring and analysing events.

The current implementation includes a Rust firmware workspace, software fault-injection experiments, serial-console interrogation of the Baochip bootloader and Xous runtime, host-side monitoring infrastructure, and a web dashboard. Our reported software experiments achieved 100/100 detections across five simulated fault scenarios, with 20/20 successful software recovery checks.

An important part of GLITCHGUARD is distinguishing physical device observations from software-generated faults and host-inferred events, ensuring that simulated results are never misrepresented as physical attack detection.

Next, we aim to implement a native Xous monitoring service, connect supported hardware observation interfaces, establish authenticated device telemetry, and conduct controlled hardware-in-the-loop fault-injection experiments.

## How it's made

GLITCHGUARD builds on an existing hardware-security research concept and development foundation. During the hackathon, the focus was on turning that concept into a modular, testable framework for the Baochip-1x platform.

The work includes developing and organizing the Rust firmware workspace, implementing the event-processing and software recovery components, building software fault-injection experiments, and integrating a Python/FastAPI host service for serial communication and event management.

We also developed a React-based monitoring dashboard to visualize device information, events, and experiment results. Another important contribution was establishing a hardware baseline through bootloader and Xous runtime interrogation, documenting device information, security-related status outputs, and the available runtime environment.

Compared with the initial concept and existing development work, the hackathon work focused on bringing these components together into a unified architecture, improving experiment reporting, and establishing a clearer distinction between simulated faults, device-reported observations, and physically measured events.

The next development milestone is native Xous service integration and direct hardware-observation support, followed by controlled physical fault-injection validation.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
