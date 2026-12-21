# Dabao Raffle

Built by **Tobias Feucht**

> A raffle you don't have to trust: an open-source chip draws the winner with its own randomness and signs it, and anyone can verify it.

[Code](https://github.com/Darsolon/dabao-raffle) · [Video](https://youtu.be/3pMqLizDpPE) · [Write-up](https://github.com/Darsolon/dabao-raffle#readme)

**Tracks:** Signing (Ethereum), Xous (Rust OS)  
**Chip features:** MMU / Xous, Crypto / Signing  
**Runs on:** Board

## The problem

I'm head of External Relations at the TUM Blockchain Club, and we raffle prizes at events. "Trust me, it's random" fits poorly with a blockchain club. I wanted a raffle where the proof is a QR code anyone can check, built on hardware anyone can inspect. Other users: meetups, conferences, giveaways, anyone who has to show a draw was fair.

## What it does

Raffles run on trust: someone clicks "random" on a laptop and everyone hopes it's fair. Dabao Raffle moves the draw into hardware you can inspect. Attendees sign up from their phones. The host connects the Dabao to Chrome over WebHID and presses Draw. A Xous app on the board takes the hash of the participant list, draws winners with the chip's on-die TRNG and signs the result with a key held in the board's keystore. The site turns the signed result into a QR code. Anyone who scans it verifies the signature in their own browser, with no server and no waiting. It accepts any Dabao's signature and marks the official demo box separately.  
This only makes sense on an open chip: on a closed MCU you must trust the vendor's word that the RNG and key storage do what they claim. With Baochip the RTL is public, so the whole chain from randomness to signature can be audited.

## How it's made

Everything is new except the Xous SDK and the btchip devcon8 workshop template I started from. New: the DRAW command in the firmware app, the WebHID host page, Supabase signup, client-side signature verification, the QR flow and the GitHub Pages deployment.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
