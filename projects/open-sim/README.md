# Open Sim

Built by **Devang Gandhi, Aditya Godase, Om Salunkhe** (Heisenbugs)

> Open-source SIM authentication for private 4G/5G networks, with keys generated in open silicon.

[Code](https://github.com/adimail/open-sim) · [Video](https://youtu.be/Jjyoco0d8x4) · [Write-up](https://adimail.github.io/open-sim/how-it-works)

**Tracks:** BIO I/O engine, Verification, Countermeasures, Xous (Rust OS), Tooling, Other  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing  
**Runs on:** Board

## The problem

A SIM holds the key that proves a device belongs on a network, and today nobody outside the SIM vendors can check how that chip makes or stores it.

- Users: operators of private 4G/5G networks, such as factories with robots and sensors, ports, hospitals and university labs. They issue their own SIMs but buy closed chips.  
- With Open SIM they can read the firmware that touches the key, check the kernel that isolates it, and inspect the chip's RTL.  
- The key is made on the chip, so no vendor ever holds a copy.  
- What excites us: the Baochip lets that audit go all the way down to the silicon, and in three days we had it answering Osmocom's challenges with a key the chip made itself.

## What it does

Open SIM runs a SIM's authentication on the Baochip-1x, and you can read every layer of it: our firmware, the OS and the chip's design. The firmware is Rust on Xous. It implements 3GPP Milenage on the chip's AES and answers the AUTHENTICATE command a phone sends to a SIM. Like every SIM, it rejects a fake network (wrong MAC, 98 62) and a replayed challenge (sync failure). Our replay check is simplified: a strictly higher sequence number, not the full TS 33.102 Annex C array.  
It talks over USB, not the SIM contacts yet. A Raspberry Pi stands in for the phone and the network, so a modem can't use the board today.  
We built it for private 4G/5G networks in factories, campuses and labs. These operators issue their own SIMs but buy them as closed chips, and have to take the key storage on trust.  
The new part is the key handling. sim provision makes a 128-bit key with the chip's TRNG. The key stays in a separate Xous process (sim-vault) that the MMU walls off from the shell. It's saved to flash only after the keystore wraps it, so it survives power-off. The operator gets a copy sealed with AES under a transport key; for the demo that key is fixed and published in the repo, and a real deployment would agree one per operator. The dashboard shows only a 6-hex-digit fingerprint. An OLED on the chip's I2C pins shows the SIM's own result for each login.

## How it's made

We brought in Xous, the Baochip toolchain and the Baochip app template (a shell with AES, TRNG, I2C and USB commands):  
- Milenage f1-f5* on the chip's AES, tested against the 3GPP vectors on a laptop  
- USIM files, APDU handling and AUTHENTICATE  
- sim provision: a TRNG key, sealed for the operator, with a key check value as its fingerprint  
- sim-vault: the key in its own Xous process, wrapped by the keystore, kept through power-off  
- sim trace and sim aes-check  
- OLED result cards for every SIM step  
- a fix for the Xous USB console freezing on burst input (2 ms per character)  
- the Raspberry Pi network simulator and provisioning bench web app (issue, register, verify, connect to a network core)  
- tests: 5 scenarios, Osmocom OsmoHLR challenges, a test certificate  
- firmware release CI, the website, the README and docs, and the demo video

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
