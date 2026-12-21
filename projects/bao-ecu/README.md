# Bao ECU

Built by **Armstrong Subero**

> An open chip without a native CAN controller emulates one and becomes a car's ECU. A commercial tracker reads it as a production Toyota.

[Code](https://github.com/ArmstrongSubero/bao-ecu) · [Video](https://youtu.be/8prY95YsgJU?si=XmzvVaBNYLJlkEGo) · [Write-up](https://github.com/ArmstrongSubero/bao-ecu/blob/main/docs/Bao_ECU.pdf)

**Tracks:** BIO I/O engine, Tooling, Other  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board

## The problem

Automotive is the part of embedded that is hardest to get into from the outside. The software stacks are licensed, the tools cost thousands of dollars, many of the chips come under NDA, and even software related to AUTOSAR is gated. This means a student or a small shop in a place like Trinidad and other developing countries never gets to touch any of it. I write books and teach embedded systems, and I wanted something I could put on a desk for the price of two Dabaos that behaves like the network inside a car. The Dabao boards here have 'goldilocks' like peripherals that are uniquely suited to this problem.

The problem it solves is access. With Bao ECU you can learn CAN, an AUTOSAR style stack, frame authentication, key storage and safety self tests on an open chip with open code, and you can attack the bus without risking a vehicle.

The users I have in mind are students and teachers, security researchers who need a bus they are allowed to break, and people building small vehicles, robots or drones who need a CAN node with keys they can trust. The Dabao provides a feature set that is uniquely suited for that, especially in this price range and accessibility.

What excites me is that the Baochip was never designed for a car, and its BIO cores and MMU turned out to be enough to do the job with security from the first frame. I was also excited by the depth you can explore something like CAN with given the ability to implement it yourself versus other chips where you usually have a transceiver on board. I was also excited to be able to have the Baochip pretending to be a production vehicle and a commercial tracker accepting it as a production car. That was proof to me that this approach had applications beyond just a demo.

## What it does

For persons wanting to get into automotive embedded systems, they soon come to the realization that automotive electronics are closed, and the tools to learn them are very costly. Bao ECU turns a Dabao board into nodes of a production car network. The demo uses two boards, one is an engine ECU that sends road speed, engine speed, mileage, doors and brakes. The other is an instrument cluster that draws them on a display. They talk over a CAN bus facilitated by the BIO at 500 kbit/s.

The Baochip dosent have a CAN controller, so the controller is two programs on the BIO cores. Core 0 transmits and core 1 receives, and between them they handle bit timing, stuffing, CRC, ACK, arbitration and error flags without help from the main CPU. On top sits a layered stack with AUTOSAR style names, so the application only sets and reads signals.

To prove the bus is right, a stock Teltonika FMC150 4G CAN vehicle tracker sits on it with the file for a production car, and it reads speed, engine speed, mileage, doors and handbrake from my frames.

Around that are four protections. Status frames carry an AES CMAC and a counter, under a key the two boards agree fresh at every start with X25519 and signatures, so the key is in neither the source nor the firmware.

Each board's private key sits in a vault page the MMU hides from the application, and signing is a machine mode service. The engine runs IEC 60730 Class B style self tests in every 10 ms pass and drops to a safe state it reports in a signed frame. Parked and in service mode, the engine enrolls with a fleet server over mutual TLS and stages a release only if its Ed25519 signature checks.

Working today on the boards are driving, the tracker, pairing and key agreement, safe state from two injected faults, enrollment and a staged signed release. The whole car also runs in an emulator with attack and fuzz tests.

What I'd but next is an install for the staged release, a third node that attacks the bus live, and a port of a full AUTOSAR OS on top.

## How it's made

Everything specific to the car was written during the hackathon. That starts with the CAN controller for the BIO cores plus the driver that talks to them. A communication stack with AUTOSAR style layers (Com, PduR, SecOC, CanIf and Can).

On top of that I wrote the key manager that pairs two boards and agrees a fresh frame key at every start, the engine and cluster ECU firmware with the cluster screen, and a set of Class B self tests for the Baochip that run in every pass. A service mode with one click enroll and update, the PC panel, and all of the emulator tests and fuzz runs are new as well all of which have applications outside the purely automotive space. A cloud side Bao Fleet platform was also built during this build and its device client.

The project stands on code I brought in. The Dabao C SDK with its MMU sandbox and crypto drivers is mine, as are the Baochip emulator. mbedTLS is third party, and the frame layout of the car comes from the opendbc project.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
