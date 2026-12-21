# Dabaoski

Built by **Matthew Fowle** (Le Baoski)

> Two-factor key that really ties the identities together!

[Code](https://github.com/rektide/dabaoski) · [Video](https://dabaoski.superbfowle.at/video) · [Write-up](https://dabaoski.superbfowle.at)

**Tracks:** BIO I/O engine, Xous (Rust OS)  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board

## The problem

OpenSSH added post-quantum encryption based on es384-sk, but I couldn't find any hardware that could run it! And, I would have to trust the hardware key! Building an open source project for a PQC capable security key, combining hardware crypto accelerators, BIO for capacitive sensing.

There's also a flight of cross-platform micro-apps for working with the key, that compose into one giant super-app for working with the key. Typical operations are all standards based, FIDO and CTAP, and this app is entirely optional! But wanted something friendly that exposed both specific tweaks, and presented a massive single-plane-of-glass control plane.

## What it does

Dabaoski is a PQC capable security key, marrying OpenSK to secure, isolated Xous services! It acts as a regular FIDO 2.1 key, with touch provided by PB12 key.

## How it's made

Dabaoski - https://dabaoski.superbfowle.at/ - is a standards compliant, Xous powered, mmu isolated 2 factor system. FIDO, CTAP, and Post quantum! Integration with openssh, pam-u2f, system-cryptoengroll. Hardware accelerated hashing and aes-256. Chip bound ParBlock. So many capabilities! Operation protocols over postcard!

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
