# Glass-Order

Built by **Ashutosh Lakhera**

> A hardware-backed notary for private transaction ordering. Every accepted intent gets a signed receipt that anyone can verify, without trust

[Code](https://github.com/Isenvorv/Glass-Order) · [Video](https://youtu.be/8Fsun0-msFg)

**Tracks:** BIO I/O engine, Signing (Ethereum), Verification, Countermeasures, Xous (Rust OS), Tooling  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board and simulator

## The problem

Private transaction ordering has a fundamental trust problem.

A sequencer can decide what to accept, what order to process it in, and what to tell users afterwards. For traders, rollup users and anyone relying on a private mempool, trusting the operator or its cloud TEE is often the only option.

But a security promise is not the same as independently verifiable evidence.

I wanted to explore a different approach: what if the system responsible for ordering transactions also had to produce cryptographic evidence of what it accepted and in what order?

That's what Glass Order does.

It gives users signed acceptance receipts and gives independent verifiers a way to check the resulting transaction history. An operator can still refuse service, shut down the device, or drop an intent before it reaches the notary. Glass Order does not claim to eliminate those availability and pre-delivery censorship problems. It makes the ordering of accepted transactions independently accountable.

The part I find most exciting is that this entire trust boundary fits on an inexpensive, roughly $9-class open-silicon board sitting on a desk.

No proprietary cloud attestation service. No need to take the operator's word for the transcript. Just inspectable hardware, an isolated Rust process, an authenticated journal, signed receipts and independent verification.

The idea is simple: don't ask users to trust the sequencer. Give them something they can verify.

## What it does

A private sequencer controls the order in which transactions are accepted. When something goes wrong, its operator can simply say: "Your transaction never arrived."

I wanted to build something that replaces that promise with evidence.

Glass Order puts an isolated notary on open silicon. Every transaction it accepts receives a device-signed receipt containing its sequence position and a rolling transcript root. At the end of an epoch, the device signs a statement committing to the complete ordered list.

Here's how it works.

Clients submit fixed-size, encrypted intent cells. Only the notary can open them. Inside the board, ordererd runs as an isolated Xous process. It decrypts and verifies each intent, assigns a gapless sequence number, advances the transcript root, and writes the result to an authenticated RRAM journal before signing a receipt.

Each receipt is packaged into a compact GO1. token with a QR code. Anyone can independently verify it offline using the supplied Python or JavaScript verifier and the pinned device identity.

When an epoch closes, the device reveals its beacon and signs a commitment to the beacon-sorted transaction list. This makes post-acceptance omission and reordering detectable after the fact. A hardware one-way counter anchors anti-rollback protection.

The host PC is deliberately untrusted. It transports messages, but it does not decide transaction order or hold the authority to forge device receipts.

What works today:

On the real Xous kernel in hosted mode, the full lifecycle works: opening an epoch, accepting intents, generating receipts, probing process isolation, closing the epoch, exporting the transcript, and passing both independent verifiers.

On physical Dabao silicon, the notary boots, communicates over USB HID, signs status responses, exports and verifies every stored epoch, and drives the OLED.

There is one honest hardware limitation: the board's hardware-backed write quota is eight epochs, and the demonstration unit has exhausted it. The device refuses further writes cleanly and remains operational. This means the full accept-and-verify cycle still needs to be demonstrated on a fresh physical unit.

Next, I want to complete that fresh-unit hardware run and add one-click receipt lookup to the web console.

## How it's made

I built the complete Glass Order stack in one repository, not just a firmware demonstration.

That includes:

Notary firmware: ordererd and hostlink, with isolated transaction processing and authenticated communication.

BIO frontpanel firmware: QR generation and OLED integration.

Host tooling: CLI and authenticated loopback bridge.

Web console: An operator interface for managing and inspecting the system.

Smart contract: Solidity epoch anchoring and slashing tests.

Independent verification: Separate Python and JavaScript receipt and transcript verifiers.

Reproducibility: Evidence bundles, verification gates and scripts.

The most important work was getting the complete system to behave correctly across the hardware and software boundaries.

During the final hardware debugging, I traced and fixed a write-path stall: a BIO FIFO write could block the reply path. I also fixed OLED bring-up and captured the required bounded-wait changes to xous-core as reproducible patches.

The device's flight recorder, hardware responses, test suites and Git history provide the evidence of what was implemented and when.

I wanted the result to be something another developer could inspect, reproduce and build upon, rather than a demo that only works while I explain it.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
