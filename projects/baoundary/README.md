# Baoundary

Built by **Purvai Patil, Aditya Chakraborty**

> A Dabao that holds your AI agent's wallet key and signs only what your rules allow. Only its button, and its own screen, can loosen them.

[Code](https://github.com/purvaipatil/baoundary) · [Video](https://drive.google.com/drive/folders/1Enyv77gTeEzGKkgLujO_20c_7Km7-v3K?usp=drive_link)

**Tracks:** BIO I/O engine, Signing (Ethereum), Countermeasures, Xous (Rust OS)  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board and simulator

## The problem

Anyone who gives an AI agent a budget needs "spend up to X on these payees, and I can stop it with my thumb", enforced somewhere the agent can't reach. The workshop burner signs anything for anyone who reaches its USB port. Baoundary keeps the same open signer but draws a boundary around it. The rules live on silicon you can inspect, they're checked twice, and a human hand, reading the board's own screen, is the only way to loosen them.

## What it does

AI agents now hold money, and anything they read can steer them: a poisoned web page, a fake invoice, an injected prompt. Today their limits live in software that the agent, malware, or a provider can change. Baoundary moves the limits onto a Dabao the owner holds, and treats the agent and even the owner's PC as untrusted.

The Baochip generates the agent's Ethereum key with its TRNG and keeps it in RRAM. Before signing, the board decodes the transaction itself and checks the owner's rules: chains, recipients, a cap per payment, a fee cap, and a total budget. Contract calls and permits are always refused.

Two independent checks: the RISC-V CPU checks every payment in Rust, then a BIO core checks it again with the same rules written separately in C, with its own copy of the budget. The board signs only if both agree; if a glitch or bug makes them disagree, it refuses and freezes.

A screen a hacked PC can't fake: a rule change waits for a press of PROG while an SSD1306 OLED, drawn by the board from what it actually received, shows every recipient address in full, the caps and the budget. Holding PROG for 3 s freezes the board; agents can freeze it, only the owner can unfreeze it.

Anti-rollback and tamper alarm: the rules version and the freeze live in the chip's one-way counters. If the boot code's attack counters rise, the board freezes itself.

Black box: every decision goes into a hash chain on the board, signed with secp256k1 and with SLH-DSA (FIPS 205) from Baochip's own crate. The PC verifies it, so nobody can edit, remove, or reorder history.

Post-quantum account: the board also holds an ML-DSA-44 key. A hybrid ERC-4337 account (ZKNox, from the Ethereum Foundation's Kohaku) needs both signatures. EntryPoint accepted the board's payments on a Sepolia fork (creating the account on Sepolia itself exceeds EIP-7825's gas cap: measured, documented).

On the PC, baoundaryd connects any agent (MCP, Python, HTTP) and serves an owner panel.

Tested on a real Dabao:

Claude paid my MetaMask shop wallet on Sepolia and was refused for a phishing payee.  
Rule changes were approved on the OLED.  
Freeze, the black box and post-quantum payments all ran on the board.  
Tests: 62 unit tests (3,000 random transactions where Rust and C must agree) and 150+ end-to-end checks, in CI.

## How it's made

All of Baoundary was written during the hackathon.

Brought in:

btchip's Devcon 8 workshop code: the common-eth-signer crates (key derivation, transaction decoding, secp256k1) and the eth-burner app structure;  
the devcon8-workshop fork of xous-core;  
ZKNox's deployed contracts.  
New:

the policy engine and storage;  
the second check on a BIO core (C);  
one-way-counter anti-rollback and the tamper alarm;  
the PROG approval, hold-to-freeze and the OLED approval screens;  
the signed black box with SLH-DSA;  
ML-DSA-44 signing of ERC-4337 UserOperations on the board;  
a fix for a stack overflow from k256's lazy tables on Xous's 128 KiB main stack;  
baoundaryd, the MCP server, the Python SDK, the CLI, the dashboard and the owner panel;  
a patch bounding an endless wait in the Xous I2C driver;  
the docs, the threat model and the full test suite with CI.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
