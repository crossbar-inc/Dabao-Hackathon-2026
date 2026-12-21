# Leafmark

Built by **manisai, manikanta** (pup)

> Verify a mined Zcash testnet receipt on physical Dabao hardware over USB, reject bit-flipped Merkle proofs, and confirm with a PB1 touch.

[Code](https://github.com/manisaigaddam/LeafMark) · [Video](https://youtu.be/zrVYHqDSzHY)

**Tracks:** BIO I/O engine, Verification, Countermeasures, Xous (Rust OS), Tooling  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing  
**Runs on:** Board

## The problem

Checking whether a shielded or transparent Zcash transaction actually landed in a mined block shouldn't require trusting a screenshot, leaking a spending/viewing key, or trusting closed secure-element silicon. Leafmark proves inclusion independently on reproducible, open-silicon Xous hardware with physical touch presence—and explores how Baochip-1x's BIO cores, ComboHash, and 4096-bit arithmetic constraints behave under real Zcash/post-quantum workloads. Users include auditors, merchants, and privacy-wallet testers who want verifiable offline/hardware receipt checks and empirical Baochip-1x benchmarks.

## What it does

Wallet screenshots prove nothing without trusting the wallet owner, while sharing viewing or spending keys leaks privacy. Leafmark lets anyone verify that a public Zcash testnet transaction appeared in a mined block on a physical Baochip Dabao board without any wallet key.

The Python host CLI fetches public testnet data from CipherScan, verifies canonical status and contiguous transaction ordering, rebuilds the double-SHA-256 Merkle tree, and stages a compact 65-byte proof (1-byte index + 32-byte txid + 32-byte sibling) over USB CDC-ACM (1,000,000 baud) to ironbao-fw/0.3.0 running on Xous. Before submitting the genuine proof, the CLI flips 1 bit and confirms Dabao rejects it (InvalidMerkleProof), then verifies the real proof against a checkpoint root pinned in firmware (block 4,667,941) and waits for a capacitive touch and release on PB1. Offline mode re-verifies the saved proof without network or hardware.

Alongside receipt verification, Leafmark benchmarks three Baochip-1x modules on physical silicon: (1) zero-reconstruction 2-of-2 Pallas FROST approval gating with 5/5 policy-attack rejections (pke probe remains an open timeout at MFSM 0x70), (2) 49 tiled 54-bit polynomial products (Z_8380417[x]/(x^256+1)) matching 3/3 ML-DSA reference digests on the Xous CPU, and (3) hardware ComboHash + quad-core BIO WOTS+C hash chains (17 ms on 1 worker ? 5 ms on 4 workers, 10 ms with 2 active TRNG decoy cores). Next steps: authenticated block header updates beyond a single checkpoint and resolving PKE MFSM 0x70 initialization.

## How it's made

Built the entire Leafmark stack during this hackathon on top of upstream xous-core: the Xous firmware app (ironbao-fw/0.3.0), #![no_std] crypto crate, BIO C hash-chain workers, Python host CLI, unit tests, and hardware verification against a public Zcash testnet transaction (a230c544..., block 4,667,941).

The entire Leafmark / ironbao-fw/0.3.0 Xous application (firmware/ironbao-app), #![no_std] crypto crate (crates/ironbao-core), xous.patch (page-isolated SCE mapping + opt-in PKE clock feature), PicoRV32 BIO C workers (bonsai_worker, blinding_decoy) with .rodata-free stack tables and errata patching, 65-byte Merkle receipt verifier + PB1 captouch confirmation, Xous CPU ML-DSA packed ring multiplier, Python host CLI (leafmark.cmd / host/ironbao_cli.py) with Win32 CDC fallback, 18 Python tests + 8 Rust tests.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
