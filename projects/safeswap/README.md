# SafeSwap

Built by **Shri Zzz**

> Updates on probation: a BIO core watches each new version's heartbeat, auto-rolls back bad ones, and an RRAM counter blocks old versions.

[Code](https://github.com/shrixvxv-prog/safeswap) · [Video](https://youtu.be/uiNm0T4jjh8) · [Write-up](https://github.com/shrixvxv-prog/safeswap#readme)

**Tracks:** BIO I/O engine, Verification, Countermeasures, Xous (Rust OS), Tooling  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board

## The problem

Over-the-air updates are the riskiest moment in a device's life. A bad push bricks fleets, and downgrade attacks quietly undo security fixes. Most microcontrollers can't defend against both: their watchdog is a fixed timer, they have no real process isolation, and their anti-rollback is a few one-shot fuses. Phones solved this years ago with A/B updates and rollback indexes; small devices never got it. The Baochip-1x has every piece needed: a programmable BIO core as an independent watchdog CPU, an MMU, and RRAM one-way counters. And it's open, so the protection can be verified rather than trusted.

Users: anyone shipping devices that update in the field, such as routers, hardware wallets, industrial sensors, and medical and IoT devices. What excites me is that "an update can never leave the device dead, and an old vulnerable version can never come back" becomes a guarantee kept by the silicon, not by hoping the software is right.

## What it does

The problem: one bad firmware update can brick a whole fleet. In October 2023 a single event bricked more than 600,000 home routers in 72 hours, and the ISP had to physically replace them. Attackers also go the other way: they push a device back to an old, validly signed version that still has a known hole ("Windows Downdate", Black Hat 2024). A signature check alone stops neither.

My approach: SafeSwap makes the Baochip-1x itself responsible for every update.  
1. Signed: every update is an Ed25519-signed capsule (SSW1 format). One flipped bit and it is refused before it is stored.  
2. Trial first: a new version is written to the inactive RRAM bank (header last, so the commit is atomic) and runs in its own MMU-isolated Xous process for a 6-second probation.  
3. Independent watchdog: while it runs it must send a heartbeat, written straight into the BIO block through its own mapping, never through the supervisor. A BIO core running my own watchdog assembly counts the beats in 400 ms windows.  
4. Auto undo: three silent windows trip the watchdog and the supervisor switches back to the last good bank. A reset during probation also rolls back at boot.  
5. No going back: when a version passes, an RRAM one-way counter is raised to its version number. Anything below that floor is refused forever, even with a valid signature.

Working today on a physical Dabao: the board runs six scenarios by itself and a Web Serial dashboard shows them live. Good v1 and v2 are confirmed (floor 0 -> 1 -> 2). A hanging v3 is rolled back by the BIO watchdog 2.05 s after it starts. A replayed, signed old v1 is refused (below the floor). A tampered v2 is refused (bad signature). A rogue v4 that reads memory it doesn't own is killed by the MMU and rolled back in 1.77 s. 6/6 correct; the chip's raw log is in the repo.

Next: native Xous apps as updates instead of bytecode capsules, a reliable USB upload path, app-specific health checks beyond liveness, and keeping the signing key in a second Baochip.

Repo: https://github.com/shrixvxv-prog/safeswap

## How it's made

New during the hackathon (everything in the repo): the SafeSwap supervisor (the "ss" command and engine thread inside dabao-console); a separate MMU-isolated slot process with a capsule interpreter; the BIO watchdog in PicoRV32 assembly (erratum-checked); the SSW1 signed capsule format and its assembler/signer (tools/ssw.py, with a dependency-free Ed25519); an installer that patches a stock xous-core checkout; the autonomous on-chip demo of six scenarios; the Web Serial dashboard with a clearly labelled simulator; prebuilt signed images, docs and the demo video.

Brought in: xous-core (dev @ 19bdc46) with its keystore, BIO HAL and bio_code! macro, the Baochip-1x bootloader, and pyserial.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
