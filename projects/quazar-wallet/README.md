# Quazar Wallet

Built by **Sagar Rana**

> PQ Hardware Wallet for post-PQAI Ethereum with Clear Signing

[Code](https://github.com/SoarinSkySagar/quazar-wallet) · [Video](https://youtu.be/KDN00G__g6E) · [Write-up](https://github.com/SoarinSkySagar/quazar-wallet/blob/main/README.md)

**Tracks:** BIO I/O engine, Signing (Ethereum), Verification, Countermeasures, Xous (Rust OS), Tooling  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board and simulator

## The problem

Every Ethereum wallet today signs with ECDSA, which a large quantum computer will break, and hardware wallets run on closed secure elements you have to take on faith. Quazar shows a wallet that is post-quantum end to end, a hash-based signature checked on chain by an EIP-8141 account, running on a chip you can actually check.

Why an open-source chip matters: a hardware wallet is only as trustworthy as the silicon under it. On a closed secure element nobody outside the vendor can see how the random number generator makes keys, where the seed is stored, or whether anything else is on the die. The Baochip's RTL is public for everything that touches our secrets (CPU, TRNG, keystore, hash engine, BIO cores, one-way counters), its die can be photographed through the back with infrared light (IRIS) and compared with the published layout, and its boot code is reproducible against published hashes. Trust comes from verification, not from a vendor's promise. For a wallet meant to protect funds for decades against quantum attackers, that matters as much as the signature scheme.

Users: Ethereum holders who want quantum-safe accounts on hardware they can verify, and the people working on EIP-8141 and leanSPHINCS, who need real signing hardware to test against.

What excites me: EIP-8141 frame transactions will bring protocol-native gas sponsorship to Ethereum mainnet, where another account pays the gas with no relayer or paymaster contract in between, and Quazar is, to our knowledge, the first hardware wallet to support it: the device shows who pays and what it costs, and the sponsor approves on their own device. And the Baochip's unusual parts fit the job: the SHA3 engine, the BIO cores and the TRNG make a large hash-based signature practical on a small microcontroller, and a BIO core makes a tamper wire that keeps watching even while the CPU is busy signing.

## What it does

Quazar is a post-quantum Ethereum hardware wallet on the Baochip-1x (Dabao board). Accounts are EIP-8141 smart accounts whose VERIFY frame checks a leanSPHINCS signature on chain (hash-based, SLH-DSA on Keccak, 5,646-byte signatures, about 91k gas to verify). The device makes the seed from the chip's TRNG and keeps it AES-wrapped under the keystore's master key. It decodes every transaction itself, shows it on its own ST7789 screen (contract calls in words through signed ERC-7730 descriptors, naming the contract and the function), and signs only after Approve and an 8-bit PIN on its two buttons; every PIN attempt advances a one-way counter first.

Signing is about 77,000 Keccak-f[1600] permutations. A scheduler spreads them over the CPU (hand-written RISC-V assembly), the combohash SHA3 engine and three BIO cores running hand-written assembly Keccak. A signature takes about 2.8 s at the chip's default 700 MHz (about 2.4 s overclocked to 800 MHz). Every signature is verified again with the CPU's software Keccak before it leaves the device.

The fourth BIO core runs a tripwire: a TRNG-seeded random signal sent from PC11 to PC10 through a wire and checked bit by bit, about a million bits a second. One wrong bit locks the device for good (PIN tries burned on the one-way counter). Putting the wire back does not unlock it; only the 24 recovery words do.

Because the Baochip's RTL is open and its die can be inspected (IRIS), every part this wallet relies on, from the TRNG and the keystore to the hash engine, the BIO cores and the one-way counters, can be checked instead of trusted. The device reports the chip's lifecycle state (developer mode, glitch alarms) on its screen, and a boot1 audit checks the boot code against Baochip's published hashes.

Working today on the board: create or restore a wallet, multiple accounts, sends and batches, gas sponsorship, multisig, personal_sign, EIP-712 and Sign-In with Ethereum, clear signing, a companion website, a Chrome extension and a demo dApp, all on a local Hegota devnet.

## How it's made

Built in this repository:  
- Device firmware (a Xous app): transaction and ABI decoding, on-chip screens, PIN and recovery flows, the hashing scheduler over the CPU, the combohash engine and the BIO cores, the hand-written BIO assembly Keccak workers, the BIO tripwire, and fault and memory safeguards.  
- The leanSPHINCS signer, batched for the hardware and checked byte for byte against the specification's known answer.  
- The wallet library: BIP-39 seed, per-account key derivation, domain-separated transaction and message digests.  
- The account contract (Yul, EIP-8141 VERIFY, gas sponsorship, key rotation), the account factory and a multisig.  
- The companion: wallet website, Chrome extension (EIP-1193, EIP-6963, EIP-5792 batches), demo dApp, and the USB bridge with the virtual display.  
- An ERC-7730 clear-signing compiler that produces a signed Merkle release the device checks.  
- Tooling: benchmark firmware (14.3 us per Keccak permutation using CPU, engine and four BIO cores), emulator end-to-end tests, a boot1 audit and hardening tool.

Brought in: xous-core (Baochip's OS, drivers and boot chain), the Hegota devnet tooling, the leanSPHINCS specification and its generated Solidity verifier, the ERC-7730 standard and registry format, and open-source libraries (RustCrypto, embedded-graphics, viem).

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
