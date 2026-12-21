# Light-Client Signer

Built by **Hum Qing Ze**

> A Dabao that checks the Ethereum chain itself before it signs.

[Code](https://github.com/Fishbiscuit/light-client-signer) · [Video](https://youtu.be/dW5T-o5ANYY) · [Write-up](https://github.com/Fishbiscuit/light-client-signer/blob/main/WRITEUP.md)

**Tracks:** Signing (Ethereum), Verification, Xous (Rust OS)  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing  
**Runs on:** Board

## The problem

Hardware wallets on sale take chain facts on trust: they decode a transaction on the device, but the recipient, the balance and the contract's state come from the computer. The Light-Client Signer makes the signer check those facts itself, so a compromised computer can stop it signing but cannot make it sign the wrong thing. It is for anyone who holds real value in a hardware wallet, and for privacy wallets such as Kohaku, whose deposit secrets come from the signer. The Baochip is a good fit: open silicon, an MMU to isolate the key, and a hash engine, all on a bare board where approval needs only the PROG button.

## What it does

A hardware wallet keeps the key safe but takes the computer's word for the facts it signs on: the address behind an ENS name, the balance, the state of a contract. If the computer lies, the wallet cannot tell.

The Light-Client Signer runs an Ethereum light client on the Baochip-1x. The board has no network: a relay on the Mac fetches data from public servers and passes it over USB, and the board trusts none of it. From a checkpoint built into the firmware, the board checks the sync committee's BLS signature on each Sepolia block header (0.75 s per header) and keeps its own verified head. It then proves ENS names, balances, nonces, contract code and storage from Merkle proofs against that head (3–13 ms per answer). When the relay swaps the address inside a proof, the board refuses.

It signs only after a 2-second hold of the PROG button, which also disconnects USB while it is held. A finger on the bare PB1 pin, sensed by a BIO core, refuses. The key is a standard 24-word recovery phrase, sealed in the chip's RRAM under a 6-word password and unlocked on the chip's hash engine in about a second.

Working today on the board: chain sync, ENS and balance proofs, transfers and contract calls signed and broadcast on Sepolia, and MetaMask reading a board-verified balance through a local RPC. Kohaku's own Privacy Pools library uses the board as its signer. The board also makes a hash-based (LMS) key and pays from a Sepolia vault that only that key can open. An AI agent can drive the wallet, but nothing is signed until the hold. Lean 4 proofs cover a model of the signing rules, and that model agrees with the Rust code on 751 tested cases.

On verification: from the chip's published RTL we found a software reset for the public-key engine and confirmed on the board that it clears the engine's stall, and our engine driver is checked against two models built from that RTL. The hash engine gives the published SHA-256, SHA-512 and Keccak answers on the silicon.

Next: an owner-signed boot chain, so that a production board keeps its secrets from whoever holds it; proofs for Kohaku's token pools; and more contract calls the board can recognise, rather than leaving them to the Mac to explain.

## How it's made

Everything in the repository was written for this entry, from 8 December: the Rust light client and signer (BLS12-381 header checks, Merkle-Patricia proofs, transaction signing), the Xous firmware patch and its lc-keyd key process, the sealed recovery phrase in RRAM, the hash-engine driver, PROG-hold approval with the BIO touch refusal, the Mac relay, the verified JSON-RPC for MetaMask, the Baoyu companion app, the Kohaku signer adapter, the LMS key and HashVault contract, and the Lean proofs with their comparison against the Rust.

Brought in, unchanged unless the patch says otherwise: xous-core v0.10.1 (patched; the patch and new files are in firmware/), the existing bio-lib touch program, the bls12_381 crate that Helios uses, Kohaku's Privacy Pools library (called as a client), and the Baochip-1x hardware source (read to build models for the public-key engine driver).

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
