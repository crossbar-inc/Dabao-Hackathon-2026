# Seedless Bitcoin MPC Signer

Built by **Prem Kumar Jerome**

> A seedless Bitcoin signer: 2-of-3 Shamir shares on Dabao boards and a browser. Any two sign; the whole key never exists.

[Code](https://github.com/BlockIndia-LLC/dabao-bitcoin-mpc-signer) · [Video](https://youtu.be/FEhZwUaNty0?si=1kLPhYq4qEozY-NU) · [Write-up](https://dabao.blocksindia.com/mpc.html)

**Tracks:** BIO I/O engine, Signing (Ethereum), Verification, Xous (Rust OS)  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing  
**Runs on:** Board

## The problem

BlocksIndia runs validators on several blockchains, so we handle keys that matter every day. A seed phrase on paper and a whole key in one device are the two weakest points we see. We wanted to find out whether an open chip could remove both.

It is for anyone who holds Bitcoin with someone else: a family, a small team, a company treasury. Two people approve a payment on their own boards, possibly in different places, and nobody ever holds the whole key or a seed phrase. What excites us is that, because the Dabao is open down to the silicon, each co-signer can check the other's device instead of just trusting it.

## What it does

A regular hardware wallet keeps the whole key in one device, backed up by a seed phrase. Both can be lost or stolen.

This signer has no seed phrase. One Bitcoin key is split into three Shamir shares: one on each of two Dabao boards and one in a browser. The shares are made together with FROST distributed key generation, so there is no dealer and the whole key never exists, not while it is created and not while it signs. Any two shares sign together; one alone can do nothing.

What comes out is one ordinary BIP-340 Schnorr signature: a Taproot key-path spend that looks the same as a single-key payment and is smaller than multisig.

Each board keeps its share in the Baochip keystore and signs only after its owner approves on the board: a touch on a bare pad, or the green button. A board with a display shows what it is asked to sign (each address and the fee) before it asks, and a status light shows what it is doing. The second signer can be in another place: they open an invite link and approve on their own board, with the requests encrypted (AES-256-GCM) over Nostr relays.

Key rotation moves your coins to a fresh 2-of-3 key: the parties create the next key beside the one in use, test it, move the coins, and only then erase the old shares. Neither key is ever whole.

Working today, on real boards: a payment confirmed on Bitcoin Signet and a key rotation payment on Testnet4, each signed by two boards. The demo video shows all of it live: two-board signing, remote signing from a second browser, a Signet payment refused and then approved on the boards, and a key rotation. A walkthrough also runs in the browser without boards.

Next: replacing a lost share and renewing all shares (both already in the FROST library we use), creating a key from different places, and keys that stay hidden until spent if Bitcoin adopts BIP-360.

## How it's made

New, built by BlocksIndia during the hackathon: touch to confirm on a bare pad (read by a BIO core); the split of the signer into two Xous processes, so the USB-facing code cannot reach the key (MMU isolation); a sealed keystore that accepts only the signing process (a change to our fork of xous-core); the whole MPC signer (key creation, signing, key rotation, and the checks the board makes on Bitcoin payments); the display, status light and button drivers; the browser's party in WebAssembly; remote signing over Nostr; the web pages; and the bootloader verification record.

Brought in: btchip's open-source Ethereum signer for a bare Dabao (USB transport, message framing and build setup, under 5% of today's signer code), which our repository is a fork of, and the Zcash Foundation's FROST library for the threshold signing maths.

Found on the way: running three BIO cores at once exposed a one-character typo in xous-core's hardware layer that switched off the clock for two cores. We worked around it in our firmware and reported it upstream: https://github.com/betrusted-io/xous-core/issues/1039

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
