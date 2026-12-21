# Dabao SHRINCS Signer: counter-guarded post-quantum Bitcoin signing

Built by **Rohan Dey**

> Post-quantum Bitcoin signing on open silicon: SHRINCS (BIP 363) on a Baochip, one-time keys guarded by a commit-before-sign counter.

[Code](https://github.com/hackable/dabao-shrincs-signer) · [Video](https://github.com/hackable/dabao-shrincs-signer/releases/download/demo/dabao-shrincs-demo.mp4) · [Write-up](https://rohandey.com/writings/post-quantum-bitcoin-signing-on-open-silicon) · [github.com/hackable/dabao-shrincs-signer#readme](https://github.com/hackable/dabao-shrincs-signer#readme)

**Tracks:** Signing (Ethereum), Countermeasures, Xous (Rust OS), Other  
**Chip features:** MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board

## The problem

Bitcoin needs a post-quantum signature that fits in blocks. SHRINCS is a leading candidate, but its compact path is only safe if the signer never reuses state, and that is hard for hardware wallets to guarantee across restores, crashes and firmware bugs. Users: anyone holding Bitcoin long-term on a hardware signer, and wallet makers who will have to implement SHRINCS. It's exciting because the Baochip has the hardware primitive SHRINCS needs (counters that can't go back) on silicon whose RTL anyone can read, so "this device can't reuse a key" could be checked down to the gates. This build shows the full flow working on the board with a simulated counter; switching to the hardware counter is the next step.

## What it does

Bitcoin's signatures could be forged by a large enough quantum computer, and moving every coin to new keys takes years. SHRINCS (BIP 363, a draft in bitcoin/bips PR #2407, spec v0.2.0) is a hash-based replacement that relies only on SHA-256 and is small enough for Bitcoin: signatures from 548 bytes. The catch: they come from one-time keys, and if a device ever signs twice with the same one, anyone can forge. Keeping that state safe through crashes, restores and power cuts is the hard part of every hash-based signer.

This project runs SHRINCS key generation and signing as a Rust command inside the Dabao's Xous console app. Before every stateful signature the board advances its counter and confirms the write, then signs, then verifies its own signature before releasing it. So a power cut can waste a one-time key but never reuse one. In this demo the counter is a rewritable RRAM slot with exactly this commit-before-sign logic; the build that uses Baochip's hardware one-way counters is a feature flag (shrincs-real-owc), not yet tested on the board because its increments are permanent.

A Tauri desktop wallet (Rust + React) drives the board over USB: it derives each key's SHRINCSnet address (P2MR, &lt;key> OP_CHECKSHRINCS), builds the transaction and signature hash, has the Dabao sign, re-verifies on the computer and broadcasts. Board-signed spends were accepted on SHRINCSnet (e.g. tx ef861e61...bc58 and 4e8fd5f6...863c).

Working today: the board's self-test matches the BIP 363 reference byte for byte, every board signature verifies under the unmodified Python reference, and many keys come from one TRNG seed that never leaves the board. Measured on the board (350 MHz, software SHA-256): keygen 7.6 s, stateful sign 0.41 s / verify 6 ms, stateless sign 42.3 s / verify 39 ms.

Next: test the hardware one-way-counter build; route the hashing through Baochip's SHA-256 engine; seed backup and restore on a device screen, with the seed encrypted at rest; a third-party-signed boot so keys are protected outside developer mode.

## How it's made

Brought in (not ours): xous-core (Xous OS, the dabao-console app, the keystore service); the SHRINCS spec and Python reference (SHRINCS/shrincs-bip, v0.2.0); the Rust shrincs crate (yuvadm/shrincs, MIT, used unmodified: it matched all 17 reference vectors); Bitcoin Core's test framework (MIT, for the first reference spend); the SHRINCSnet faucet and explorer.

New during the hackathon: the `shrincs` console command for dabao-console (selftest, keygen, keys, use, status, sign, signsl for stateless, signslow for power-cut tests); many keys from one TRNG master seed, with each key bound to its counter base; the commit-before-sign counter logic, refusal when one-time keys run out, and sign-then-verify before release; the Tauri desktop wallet (portfolio, receive with QR and faucet proof-of-work, send with transaction building and the key_version 0x03 signature hash, host re-verification, broadcast; 19 unit tests, one reproducing the accepted transaction byte for byte); the reference-vector checker; the on-board benchmarks; the demo video.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
