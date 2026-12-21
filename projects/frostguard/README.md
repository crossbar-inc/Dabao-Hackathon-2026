# FrostGuard

Built by **Eshan Das**

> A FROST threshold co-signer for Ethereum on open silicon: a hardware one-way counter makes nonce reuse, and key leaks, impossible.

[Code](https://github.com/Eshan276/frost-guard) · [Video](https://youtu.be/hnNMR834m_A) · [Write-up](https://frostguard-two.vercel.app/docs)

**Tracks:** Signing (Ethereum), Countermeasures  
**Chip features:** Crypto / Signing, Other  
**Runs on:** Board

## The problem

Threshold and MPC wallets hold billions in custody, but their safety depends on each signer remembering which nonces it has used. In software, that memory can be rolled back, and nonce reuse has leaked keys before (the PS3 signing key, the 2013 Android Bitcoin thefts). Today the hardware answer is closed secure enclaves such as Intel SGX, which you have to take on trust.

FrostGuard enforces that rule in open silicon that anyone can audit. Users:  
- individuals who want a 2-of-3 wallet without a single seed phrase;  
- teams and DAOs that want one cheap Schnorr check on-chain instead of an N-of-M multisig;  
- custodians, bridges and validators that need co-signers which can't be cloned or rewound.

What excites us is that a tiny hardware feature, a counter that only counts up, turns a real attack into a refusal, and you can read every gate that enforces it.

## What it does

FROST lets three signers share one Ethereum wallet so that any two can sign, and no single device holds the whole key. It has one dangerous failure mode: if a signer ever reuses a nonce, three public equations reveal its key share. Software signers store their nonce counter in a file, so restoring a backup, a VM snapshot or an old phone image rewinds the counter. Do that to two signers and an attacker rebuilds the full key and drains the wallet.

FrostGuard puts one of the three shares on a Dabao and stores its nonce counter in a Baochip one-way counter, which the hardware lets you increment but never decrease. Before the board releases a signature share for nonce i, it first moves the counter past i. Reflashing, rebooting or restoring a backup cannot bring that nonce back.

How it works:  
- Key generation on the chip (DKG): the Dabao creates its own share with its TRNG and stores it in RRAM. The share never exists on the laptop. Round-2 packages are encrypted with ECDH, HKDF and ChaCha20-Poly1305.  
- Signing: FROST (RFC 9591) on secp256k1. Nonces come from a TRNG seed plus the counter index, so there's no table of stored nonces to steal.  
- On-chain: a FrostWallet contract verifies the Schnorr signature for about 18k gas, using the ecrecover trick. Only a valid 2-of-3 signature moves funds.

Working today, on a real board and Sepolia:  
- on-chip DKG in 1.2 s, and a board signature share in 22 ms;  
- a real co-signed Sepolia transfer;  
- the rollback attack drains a software-only wallet live on Sepolia;  
- the same attack against the Dabao is refused with NonceConsumed, including after a reboot and a reflash.

Next:  
- a button press and a transaction display on the device;  
- storing the share in an access-controlled key slot instead of plain RRAM;  
- production-signed firmware;  
- running as a Xous app;  
- WalletConnect support so dApps can use it.FROST lets three signers share one Ethereum wallet so that any two can sign, and no single device holds the whole key. It has one dangerous failure mode: if a signer ever reuses a nonce, three public equations reveal its key share. Software signers store their nonce counter in a file, so restoring a backup, a VM snapshot or an old phone image rewinds the counter. Do that to two signers and an attacker rebuilds the full key and drains the wallet.

FrostGuard puts one of the three shares on a Dabao and stores its nonce counter in a Baochip one-way counter, which the hardware lets you increment but never decrease. Before the board releases a signature share for nonce i, it first moves the counter past i. Reflashing, rebooting or restoring a backup cannot bring that nonce back.

How it works:  
- Key generation on the chip (DKG): the Dabao creates its own share with its TRNG and stores it in RRAM. The share never exists on the laptop. Round-2 packages are encrypted with ECDH, HKDF and ChaCha20-Poly1305.  
- Signing: FROST (RFC 9591) on secp256k1. Nonces come from a TRNG seed plus the counter index, so there's no table of stored nonces to steal.  
- On-chain: a FrostWallet contract verifies the Schnorr signature for about 18k gas, using the ecrecover trick. Only a valid 2-of-3 signature moves funds.

Working today, on a real board and Sepolia:  
- on-chip DKG in 1.2 s, and a board signature share in 22 ms;  
- a real co-signed Sepolia transfer;  
- the rollback attack drains a software-only wallet live on Sepolia;  
- the same attack against the Dabao is refused with NonceConsumed, including after a reboot and a reflash.

Next:  
- a button press and a transaction display on the device;  
- storing the share in an access-controlled key slot instead of plain RRAM;  
- production-signed firmware;  
- running as a Xous app;  
- WalletConnect support so dApps can use it.

## How it's made

Everything in the repo is new. We built:  
- the no_std signer core with the write-ahead counter rule;  
- on-chip DKG;  
- the Dabao firmware and its USB command set;  
- the fg host CLI;  
- the nonce-reuse attack tool (key recovery and wallet drain);  
- the FrostWallet verifier contract with Foundry tests;  
- the Sepolia scripts;  
- the landing page, docs and demo video.

What we brought in:  
- the Zcash Foundation frost-secp256k1 crate;  
- xous-core's bao1x-hal and bare-metal app framework;  
- dabao-sdk's serial_flash.py for loading firmware;  
- forge-std;  
- a design template for the landing page's look.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
