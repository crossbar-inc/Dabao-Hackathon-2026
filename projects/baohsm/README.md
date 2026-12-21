# baohsm

Built by **Bryan Prather-Huff**

> An open hardware security module for the Baochip-1x, with a PKCS#11 module

[Code](https://github.com/bryandph/baohsm) · [Video](https://github.com/bryandph/baohsm/blob/main/docs/demo.md)

**Tracks:** Verification, Countermeasures, Xous (Rust OS)  
**Chip features:** MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board

## The problem

I have used Nitrokey HSMs in my homelab to run my own CA and seal my secrets vault for a few years. I want HSMs to be more accessible and have always been frustrated by the absurd pricetags from commercial vendors that derive from their verification programs.

I really want to normalize HSMs and setting up CAs for lab and SMB deployments in a secure manner. The purpose of this project is to make running a self-hosted CA securely using common software as cheap and easy as possible. The target audience is any technologist, sysadmin, educator, or homelabber who could have use for a fully functional HSM to experiment, learn, and teach with.

## What it does

BaoHSM is a xous app running on the Baochip 1x which implements a hardware security module interface inspired by the Nitrokey HSM PKCS#11 interface. It comes with a PKCS#11 module compatible and tested against OpenSSL/OpenSC, OpenBao, and step-ca, and on Windows a CNG key storage provider so Windows applications can use its keys; I've used it on the board with AD CS to issue a certificate for an ECDSA key. It implements AES-256-GCM, ECDSA on P-384 and P-521, RSA-3072 and 4096, Ed25519 and ML-DSA in software from external projects (mostly RustCrypto) where accelerators are not used. The chip's PKE is used to accelerate ECDSA and RSA, and its AES engine to accelerate AES-GCM. TRNG is used heavily throughout and the one-way counters are used for PIN protection.

Everything claimed above is working and tested against interop software including p11test for the PKCS#11 module on a host. There are benchmarks showing crypto performance on chip as well as comprehensive test suites included in the repo.

I want to harden the design more, and implement more verification and proofing. I'd like to make the Windows board testing reproducible, as the Linux interop tests are. I'd also like to extend trust over the USB link by encrypting and authenticating that path as well. Additionally I'm thinking about capacitive touch confirmations for privileged PIN actions, LED indicators, additional entropy sources, or other IO with the BIO cores. I'm also really interested in the embassy-rs HAL that is being developed for the bao-1x.

## How it's made

TBH I didn't know there was a hackathon going on, just joined the Baochip Discord a few days ago and saw it. I got an email from CrowdSupply about Dabao availability a couple months ago, picked one up, and just got around to implementing this project in the past week. My commit history is in the repo and accurate.

I have taken lengths to attribute derived code, even if synthesized through an LLM, and have clearly denoted where this exists.

What I built:

- The firmware: a Xous service that holds the token, generates and uses keys, checks PINs and speaks a small framed protocol over USB serial.  
- Rust drivers for the chip's public-key and AES engines, ported from CrossBar's C SDK, with software fallback and checks against software on the board.  
- PIN attempts counted on the chip's one-way counters, and in OEM mode the token wrapped under a key derived from the collateral keys. I ran Baochip's six third-party boot1 tests on my board to prove the collateral is lost when an unsigned boot1 loads.  
- A PKCS#11 module for the host, tested with OpenSSL, OpenSC, OpenBao and step-ca; a baohsm command for sealed backups; and an emulator so it can all be tested without a board. The module, tool and emulator also run on Windows, along with a CNG key storage provider for RSA, ECDSA and ML-DSA keys. I tested it by hand on the board on Windows: an ECDSA key enrolled with AD CS through Certificate Manager, with the key's UI policy and a PIN prompt. That test isn't scripted in the repo yet; CI covers the provider against the emulator.  
- Verification:  
  - fuzzing, Kani proofs and Miri;  
  - Wycheproof and ACVP vectors;  
  - a harness that cuts power at every storage write;  
  - OpenSC's p11test;  
  - timing tests on the board.  
- Reproducible Nix builds, Linux packages, and a signed v0.2.0 release with build attestations.  
- For this submission: the recorded demo and the scripts that make it.

External code includes RustCrypto crates, register sequences ported from CrossBar's daric-sdk, and changes to a fork of xous-core; LICENSE.md lists each derived file and the README credits the projects I drew on.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
