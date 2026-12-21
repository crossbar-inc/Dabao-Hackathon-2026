# Verity Signer

Built by **Thomas Marchand**

> My attempt at the most paranoid hardware wallet possible: an open-source, formally verified post-quantum signer with minimal attack surface.

[Code](https://github.com/Th0rgal/verity-signer) · [Video](https://youtu.be/oIQAIC3iI-w) · [Write-up](http://share.thomas.md/verity-signer)

**Tracks:** Signing (Ethereum), Verification, Countermeasures, Tooling  
**Chip features:** Crypto / Signing, Other  
**Runs on:** Board

## The problem

Honestly because it is the first time I heard about an inspectable open source hardware and I wanted to find a use case for formal proofs at the hardware level.

The problem solved is the trust in your software, assuming IRIS already solved the trust in the hardware. This hardware signer is an example/prototype, but the compiler backend could be used to secure any kind of software running on this chip.

## What it does

The challenge was to try to remove every I would normally have to trust and see what is left. The pitch is that anyone can buy an open, physically inspectable chip, wire his own button and screen, flash this firmware with no OS, and review a formal proof that his key cannot be exfiltrated and that a signature only exists if he presses confirm.

The keygen, the signer, the protocol state machine and the two-slot power-loss journal are proven to implement the correct algorithm (directly against ethereum/lean-sphincs specification) and to not leak the secret (it only leaks a valid signature derived from the secret, when approved by a user).

The cool thing is this formal verification doesn't use a model of the firmware that has to be trusted, instead the certified Lean4 compiles through a custom backend (lean-native), formally proven to preserve the semantics down to freestanding RV32IMAC (fixed buffers, no heap, no runtime, no OS). The backend for this compiler is in a separate repo but it is part of my submission for this hackathon. On top of that, sail proofs check the lowered instructions and the memory isolation (PMP/PMA) at the machine level, against the official RISC-V Sail model. The non-proven remaining glue is a tiny bare-metal HAL handling reset/trap startup, polling USB CDC, PC13, ReRAM and the OneWayCounter. This is only 1,327 lines of C99 and RV32 assembly (plus ~110 lines of headers), which can be reviewed by a human.

It is also very fast, because the signing runs on the hardware Keccak engine (SCE), which took signing from ~7 minutes (on X) to 5.84 seconds.

Signing requires a physical press on SW2 / PC13, and every signature consumes a ticket from a strictly monotonic budget held in RAM plus hardware one-way counters (the theorem is inspectable) so a power cut or a replayed host can't buy you a second signature. In theory we would also want to prove what is displayed on screen, but I didn't receive my connector to wire it to my refurbished ledger flex in time, so this is what I will build next when aliexpress delivers it.

## How it's made

- verity-signer, tested on device: https://github.com/Th0rgal/verity-signer  
- a compilation backend for RV32IMAC within lean-native (a project which already existed before the hackathon, but the backend is part of my submission): https://github.com/Th0rgal/lean-native

I am also experimenting with BIO cores to further accelerate the signing but this doesn't work yet so I didn't include it in my submission. You may however find it when reviewing the repo tomorrow.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
