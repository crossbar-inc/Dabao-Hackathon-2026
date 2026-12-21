# Trust Issues

**2nd place**, Dabao Hackathon 2026

Built by **Debjit Bhowal**

> An Ethereum signer on the Dabao that proves the chain, simulates the transaction and enforces your rules before it signs

[Code](https://github.com/debjit-bw/dabao-hardware-experiments) · [Video](https://youtu.be/h6EaP8AlgPs) · [Write-up](https://github.com/debjit-bw/dabao-hardware-experiments/blob/main/DESCRIPTION.md) · [dabao.debjit.dev](https://dabao.debjit.dev)

**Tracks:** Signing (Ethereum), Verification, Countermeasures, Xous (Rust OS), Tooling  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board

## The problem

the open RTL, a verifiable board and an open silicon are essential for our project because we are trustlessly verifying a tx's state changes on the board directly and in that situation where you are treating the board signer as the last line of defence, you would want to verify what is getting executed.

## What it does

Hardware wallets protect the key, but they sign whatever the computer asks for. In the Bybit hack, the signers approved what a tampered screen showed them and lost about $1.5 billion. Trust Issues is a signer that doesn't believe the computer it's plugged into.

Before every signature, the Dabao:

- checks the chain itself: a light client on the chip verifies the sync committee's BLS signature over the latest block;  
- checks the state against that block with Merkle proofs, and runs the transaction in an EVM (revm) on the chip. Missing or wrong state fails closed;  
- checks that every effect it finds (transfers, approvals, swaps, deposits) is explained by what the user would be shown (ERC-7730);  
- applies the owner's rules from RRAM: daily limits, allowed recipients, fee and slippage caps, and vault share value;  
- signs in a separate process that alone can reach the key.

The three parts (USB parser, verifier, signer) are separate Xous processes, walled off by the MMU.

It also co-signs for a 2-of-3 Safe used by an AI agent. Each co-signed batch ends with an on-chain postcondition, so if the world changes between the board's check and inclusion, the whole transaction reverts.

Working today on Sepolia, on the board: payments, WETH, Uniswap swaps and vault deposits signed and landed, with gas and logs matching the board's prediction. Refused on the board: a prompt-injected agent paying an attacker, a vault inflation attack that every event check passes, tampered proofs, and stale headers. A full check takes under a second.

## How it's made

Dependencies: xous-core (the Devcon 8 workshop branch), the eth-burner app as a reference for USB HID, and open-source libraries: revm, Paradigm's stateless trie code, alloy, arkworks BLS12-381 and k256.

Built during the hackathon:  
- the signer itself: the transport, verifier and signer processes;  
- the on-chip light client;  
- witness-verified simulation and the effects inspector;  
- the ERC-7730 checker with our descriptors;  
- the policy engine;  
- the Safe co-signer and the on-chain postcondition contract;  
- the host companion;  
- bao-mcp, an MCP server that gives an AI agent the wallet.

In Xous (our fork):  
- a build fix for Rust 1.100;  
- keystore slot ownership;  
- the BIO DMA fix;  
- the signer as process 3.

On the silicon, from the RTL:  
- the Keccak hash engine driver;  
- a reverse-engineered PKE driver (it doesn't complete a job on our A0);  
- a custom boot1 for a hardware-protected key (built and checked, not installed).

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
