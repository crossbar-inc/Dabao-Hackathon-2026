# Dabao N64 Keychain

Built by **MULLER REBEYROL Marian**

> A Baochip-1x based keychain for N64

[Code](https://github.com/marian-m12l/dabao-n64-keychain) · [Video](https://www.youtube.com/shorts/eWoegbco6p8)

**Tracks:** BIO I/O engine  
**Chip features:** BIO cores, Crypto / Signing  
**Runs on:** Board

## The problem

I built it mostly to finally dive into the baochip tooling, and especially to try my hand at BIO. Being used to the Pi Pico's PIO, I was eager to discover BIO and was not disappointed :) Business-wise, I realize my submission is quite silly ;) but a similar solution could certainly be used in a more serious context.

## What it does

The Baochip firmware implements the Joybus proprietary protocol as a device, to answer commands sent from a N64 rom over the controller port.  
Custom commands are sent from the N64 to generate a key for the player, cipher and decipher the game progression for an encrypted-at-rest game save.  
To be able to load a game save and resume progression, the player needs to plug the baochip.

## How it's made

The hackathon was the kick I needed to finally start building a firmware and play with BIO. So, all baochip firmware was done during the hackaton.  
The N64 rom leverages some of my previous work with libdragon, but was also made during the hackaton, as well as the custom commands.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
