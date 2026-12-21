# Fanguard

Built by **Sina Mahmoodi, Guillaume Ballet, Amin Talebi** (Natural Intelligence)

> Hardware-enforced protection for credentials on a developer machine

[Code](https://github.com/gballet/dabao-fanguard) · [Video](https://drive.google.com/file/d/164i9Q0zszeqQkf5JvcjpVmRutGBDGJiO/view?usp=sharing) · [Write-up](https://github.com/gballet/dabao-fanguard/blob/master/hackathon.md)

**Tracks:** Signing (Ethereum), Xous (Rust OS), Tooling  
**Chip features:** MMU / Xous, Crypto / Signing  
**Runs on:** Board

## The problem

The three of us have been targeted via fake interviews. And these attacks are only getting harder to spot.

Standard hardware keys like a YubiKey don't really cover this: they protect SSH or GPG keys, not all the plain credential files dev tools expect on disk. And even if you used a YubiKey to approve access, it has no screen, so you're tapping blind without seeing what file is being opened. We also don't like that its firmware is closed.

## What it does

The problem: Any process running as your user such as a compromised npm hook, rogue script, or runaway AI agent can silently read your SSH keys, cloud credentials, and wallet keystores.

Our approach: dabao-fanguard gates Linux fanotify permission events with a Dabao dongle. Users install our daemon which is comprised of a C event loop + Zig parsing code via the installer and select the files they'd like to protect. When a process opens or executes a protected file, the kernel pauses it and the daemon sends a request for signature over USB. Only an Ed25519 signature from the dongle allows access.

The Dabao runs a Xous app in Rust that holds keys per profile in the Baochip keystore. When a request comes in, the I2C OLED shows which profile and file is being asked for; holding the button for 2 seconds signs and allows it, while a short tap denies. On the Linux side, the daemon still tracks protected files after they are moved or hard-linked. We also put together an npm hook demo to test credential theft and a software simulator so you can run the tests without a board.  
We've kept working on Fanguard since we submitted, and we'd like to update our entry. The short version:

Post-quantum signatures. The dongle now signs every approval twice: with Ed25519, as before, and with SLH-DSA, a hash-based scheme that should hold up against quantum computers. Both have to check out before a file opens. The new signature takes about 2.2 seconds to compute on the board, which sounds slow, but we think it's fine. Approving already means holding the button for 2 seconds, and we start computing as soon as the request comes in, so you barely notice the wait.

macOS support. Fanguard now has a macOS version too, built on Apple's Endpoint Security framework. We've only run it in a VM so far. Running it on a normal Mac needs a special entitlement from Apple, and ours didn't arrive in time.

Attacks and defences. We collected a list of ways someone might try to get around Fanguard, tried them in a VM, and wrote up how we protect against each one, along with the gaps that remain.

## How it's made

We started from scratch.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
