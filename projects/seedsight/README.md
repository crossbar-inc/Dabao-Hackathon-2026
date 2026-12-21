# SeedSight

Built by **Ram Narayan**

> Your seed phrase, with a receipt: two judges check the Baochip's raw TRNG before a key exists, and any PC can audit it.

[Code](https://github.com/ramn36969-hub/seedsight) · [Video](https://youtu.be/V4C1ege6iN8)

**Tracks:** BIO I/O engine, Verification, Countermeasures, Tooling, Other  
**Chip features:** BIO cores, Other  
**Runs on:** Board

## The problem

How did you use AI and for what? *  
Where did you use AI and how? Be specific.

Be specific.

A wallet is only as safe as the random number it started from, and today nobody can check that number; users take it on faith. The Baochip is the first chip we can use where the design is open and the raw noise is reachable, so for once we can show evidence instead of asking for trust. Users: anyone who keeps crypto on a hardware wallet, wallet makers who want to prove their key generation is sound, and auditors and researchers who test random number generators. What excites us is turning "trust me, it's random" into a receipt anyone can recompute.

## What it does

Every hardware wallet key starts as one random number, and owners have to trust that the chip's random number generator worked. Closed secure elements only hand out post-processed output, so a broken or swapped source is invisible. Milk Sad (CVE-2023-39910) showed what happens: a wallet tool seeded its generator with the clock, the keys looked random, and attackers regenerated them.

SeedSight makes every key come with proof. It reads 1,024 bytes of raw output straight from the Baochip-1x TRNG registers, before any processing. Two judges run NIST SP 800-90B health tests (Repetition Count and Adaptive Proportion) on those samples, plus an entropy estimate: we claim 4 bits per byte and the board measures 5.2–5.8. The key is then bound to the exact samples the first judge saw: the fingerprint of the judged samples must equal the fingerprint of the key's samples. Only then does SHA-256 of the samples become a 24-word BIP-39 phrase. An Ed25519-signed entropy receipt records the source, both verdicts, the binding and the key id. Any PC can audit it from the receipt and the saved samples and print MATCH.

Health tests catch broken sources but not a seeded generator, which looks perfect. That is why the binding exists. In our demo, a firmware that swaps in a clock-seeded MT19937 passes both health tests but fails the binding, and the key is refused. Forced through, the audit says MISMATCH and our attacker tool recovers the seed in 0.025 s.

Working today: live on a physical Dabao running the official baremetal image. The PC reads the TRNG over the USB console and runs the CPU-side judge, receipt and audit. The BIO judge is written in C and compiles with zig 0.15; a PC stand-in plays it for now, labelled SIMULATED. Every key is a test key.

Next: Judge 1 on a real BIO core reading the TRNG through BDMA, keys generated and signed on-chip, receipts stamped with an app one-way counter, and the TRNG's own hardware health test as a third judge.

## How it's made

New: the whole SeedSight project. That covers:

raw TRNG capture over the USB console;  
the NIST SP 800-90B health tests and the entropy estimate;  
the same-samples binding and BIP-39 derivation;  
Ed25519 entropy receipts and the PC audit;  
the Milk Sad-style weak-generator simulation and seed cracker;  
the live web dashboard;  
the BIO judge program in C;  
22 automated tests.

Brought in: the official xous-core CI baremetal image (unmodified) and the USB console approach from our earlier SourceMatch project.

Code: https://github.com/ramn36969-hub/seedsight

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
