# witness

Built by **soumyadeep bhowmik**

> A hardware wallet that simulates your transaction on proven chain state, shows what really happens, and makes the chain enforce it.

[Code](https://github.com/soumyacodes007/witness) · [Video](https://www.youtube.com/watch?v=TnlYiTa1fTM)

**Tracks:** Signing (Ethereum), Verification, Countermeasures, Xous (Rust OS)  
**Chip features:** MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board

## The problem

blind signing is how the biggest hacks happen. Bybit's signers saw a normal-looking transaction on trusted hardware and lost $1.5 billion. Today's hardware wallets either show unreadable calldata or repeat whatever the host tells them.

Witness lets the device check the chain itself and sign only an outcome it has proven. The chain then enforces that outcome.

Users:  
- Safe multisig signers and treasuries;  
- exchanges and custodians;  
- anyone approving contract calls they can't read.

What excites us is that an open, auditable chip like the Baochip is exactly where this belongs. You can check the device that checks the chain.

## What it does

Hardware wallets show you calldata, or a simulation a server ran for you. Both trust the host. Bybit's signers approved what looked like a transfer; it was a DELEGATECALL that swapped their Safe's implementation, and $1.5 billion left. A simulation can also be honest when you sign and wrong by the time the transaction lands (TOCTOU).

Witness moves the simulation onto the device and anchors it to the chain:  
1. Proven state. The host sends a proof bundle: a block header plus Merkle-Patricia proofs for every account, storage slot and code blob the transaction touches. The device checks each proof against the header's state root.  
2. On-device execution. The device runs the transaction in its own EVM (revm) on proven state only. If execution reads anything unproven, it refuses (`MissingState`); it never falls back to the host.

3. Effects, not calldata. The screen shows what actually happens: balance changes, approvals, DELEGATECALLs, Safe implementation/owner/threshold changes, code changes.  
4. Outcome lock.The  device signs a wrapped transaction that re-checks those results on-chain. If a proxy is upgraded after signing, the transaction reverts.  
5. Anti-rollback. The device keeps its highest accepted block (its "tip") in a one-way counter and refuses older headers.

## How it's made

Everything in the repo was written during the hackathon (all 72 commits are dated 2026-12-14)

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
