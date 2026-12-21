# BIO Tamper Mesh

Built by **Advait Andhale**

> An active tamper mesh on the Baochip BIO: touch, probe, bypass or cut the wires and the key in RRAM is zeroized.

[Code](https://github.com/advait87/biomesh) · [Video](https://youtu.be/ex_CTq7LG-4) · [Write-up](https://github.com/advait87/biomesh#readme)

**Tracks:** BIO I/O engine, Verification, Countermeasures, Xous (Rust OS)  
**Chip features:** BIO cores, MMU / Xous, Other  
**Runs on:** Board and simulator

## The problem

Most projects on this chip keep keys on it: signers, HSMs, wallets. The on-die mesh protects the die, but nothing defends the board around it, where an attacker can probe a bus, bypass a trace or open the enclosure. Off-die meshes usually come from a dedicated tamper-supervisor or secure-element part. The BIO is open RTL sitting directly on the pins with a 700 MHz counter, so it can be that tamper controller, and its measurement path can be checked down to the gates. Users: anyone building a key-holding device on the Baochip. Route a guard trace or enclosure foil to a spare pin, link the library, and a confirmed tamper wipes your keys. What excites me is that this chip lets it be done in the open: the same program runs on silicon and in simulation of the real RTL, so every claim can be checked.

## What it does

Secure elements and HSMs protect keys with an active mesh: wires that are constantly checked, so cutting or probing them wipes the key. The Baochip-1x has one on the die. BIO Tamper Mesh extends that idea off the die, to the board or the enclosure, using the BIO.

One BIO core runs the mesh (under 1 KB of C). Every round it drives a fresh TRNG-seeded challenge onto each wire loop and checks the far ends read it back, which catches cuts, shorts, bridges and replayed recordings. Then it times each wire's edge against the 700 MHz cycle counter. That RC delay is a fingerprint of the physical wire: a probe or finger adds capacitance (slower), a bypass jumper removes most of the loop (faster), a cut never arrives. Bare pads are timed by hardware edge capture: the pad's own rising edge clocks the BIO core, so the edge is timestamped to within one count.

On the main CPU, a Xous guard thread enrolls the fingerprint and watches. It arms automatically at every boot while a secret is sealed, and the console stays free. On a confirmed anomaly it zeroizes a 32-byte secret in an RRAM key slot behind the isolated keystore process, verifies the wipe, and writes a tamper log that survives reboots and reflashing.

## How it's made

All of it is new for this hackathon, built on upstream xous-core, bio-sim and the BIO toolchain: the BIO mesh program (bio/mesh/main.c); the Xous driver, detector and background guard in bio-lib, now a reusable API (MeshGuard / GuardHooks, docs/SDK.md); the mesh console command with the RRAM vault and tamper log; a co-simulation harness that puts a physical wire model in the loop with bio-sim, including a bio-sim bug fix; the attack matrix and live dashboard; flashing and console tools; silicon logs; and the explainer video, written as code (Remotion). From upstream I reused the captouch edge-capture pattern and the keystore app-key slots. The Xous changes ship as 11 patches against xous-core, and the tested firmware is release v1.0.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
