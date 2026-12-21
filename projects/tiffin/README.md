# Tiffin

**1st place**, Dabao Hackathon 2026

Built by **Akuti**

> A security key you install apps on: passkeys, SSH, smart cards, post-quantum Ethereum, each MMU-isolated with its own keys. No reflashing.

[Code](https://github.com/0xAkuti/tiffin) · [Video](https://vimeo.com/1255535094/87e7d73bed) · [Write-up](https://tiffin.akuti.xyz)

**Tracks:** BIO I/O engine, Signing (Ethereum), Countermeasures, Xous (Rust OS), Tooling  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board and simulator

## The problem

I wanted one open device for all the small secrets I use every day (passkeys, SSH, GnuPG, 2FA codes, file encryption, a wallet) without trusting one big firmware blob for all of them. Hardware keys today are either closed, or open but run one app at a time, or let several apps share one trust domain. Adding a feature means waiting for the vendor.

The Baochip has an MMU, which most microcontrollers don't. That makes it possible to do what phones do: separate apps, each with its own keys, installed by the user, written by anyone. Ledger isolates apps too, but on a closed chip, and apps go through Ledger to be published. On the Dabao the chip design is open, the OS is open, and anyone can publish an app.

Who could use it:

- People who want one open security device for passkeys, SSH, GnuPG, git signing, 2FA and age.  
- Developers who want to ship a security app (a signer, a smart card, something new) without writing firmware or asking a vendor. cargo tiffin new gets them a signed package, and the app can declare its own USB interface.  
- People working on post-quantum Ethereum accounts, who need a device that makes these large signatures today. A leanSPHINCS signature takes only about 1.9 seconds here.  
- The Baochip community, as a base to build on and easily share apps.

What excites me: the moment the malicious app ran on day one and read another app's secret, and then the same attack failing after the fixes. Seeing isolation actually tested, on an open chip where anyone can check, is the part I care about most. And the web version for Tiffin working like a phone which makes it super easy to use.

## What it does

Security keys and hardware wallets usually make you trust everything on them at once. A bug in one feature puts every secret on the device at risk, and a new feature means new firmware from the vendor.

Tiffin turns the Dabao into a small security device you install apps on, like a phone. Passkeys, an authenticator, age file decryption, SSH keys, OpenPGP and PIV smart cards, and a post-quantum Ethereum account and more each run as their own Xous process. The MMU keeps their memory apart. A key service in the firmware gives each app keys derived from the device's master secret, the developer's signing key and the app's id, so an update from the same developer keeps its keys and a copycat signed by someone else gets different ones. Wallet keys never leave the key service: an app gets signatures, not keys. No secret is used until you touch the board: a BIO core reads two touch pads, one to approve and one to refuse.

Apps are signed packages built with an SDK. You install them from a web page or the command line and they run a few seconds later, with no reflash; a new app needs a 2-second hold on the board. An app declares in its signed manifest what it needs, down to its USB interfaces: like a security key, a smart card, a keyboard. The firmware builds the Dabao's USB device from the installed apps, and a keyboard or mouse app can only type or click right after a touch. Installed apps run their code straight from RRAM, so each needs about 80 KiB of RAM instead of up to 290, and five or six run at the same time.

To test the isolation I wrote a malicious app with a valid signature and the same rights as any other app. It tries 42 ways to get at the others: their keys and wallets, memory and stored data, the crypto engine's DMA, the app store, fake touches. All 42 fail on the board. On the first day two of them worked: a test app read another app's secret by going around the MMU with DMA. Closing those holes in Xous was a large part of the work.

Working on the board today: 17 apps (security key with passkeys, authenticator, age with post-quantum recipients, SSH with a post-quantum hybrid key, OpenPGP card for GnuPG, PIV card for OpenSC, PQ Account, Ethereum, Nostr, passwords, a keyboard, a mouse, media keys, a few games and more), a web manager where apps bring their own pages, a CLI and TUI, a recovery phrase and encrypted backups, and full docs at tiffin.akuti.xyz/docs.

Next steps would be a bootloader that only takes Tiffin-signed firmware. Today the board is in developer mode, so anyone who can reflash it can read the keys. After that: get the Xous fixes upstream, a hardware lock on the master secret, and a screen so you can see what you approve.

## How it's made

All of Tiffin was written during the hackathon, from Nov 26 on: about 1,000 commits over five repositories.

Brought in: xous-core (the dev branch of Nov 23) and Baochip's bootloader, RustCrypto primitives (SHA-2, SHA-3, HKDF, P-256, secp256k1, Ed25519, X25519, ChaCha20-Poly1305), the ml-kem crate, the Ethereum Foundation's leanSPHINCS verifier contract, and on the computer side Python's cryptography, Svelte and Astro.

New:

- Firmware (xous-core branch tiffin, ~200 commits, +20,000 lines): the hardware lockdown that closes the DMA holes, caller checks in the system services, the key service (app keys, and wallet signing without handing out keys), app identity checked at load, runtime installs behind a touch, the app store in RRAM with execute-in-place, per-app RAM limits, touch approval on the BIO, Keccak on the BIO, a USB device assembled from the apps' signed declarations (HID, smart card reader, Ledger), a touch gate for keyboard and mouse actions, release and bench builds.  
- Fixes to Xous bugs found on the way: an ended process's slot couldn't be reused, out of memory stopped the whole system, sending a page you don't own crashed the kernel, unaligned RRAM writes overwrote nearby bytes, a restarted app's threads could hang, and a page-offset bug in the apps image tool. Not reported upstream yet.  
- SDK (tiffin-sdk, on crates.io): for creating your own Tiffin apps from template and building signed packages, the manifest format, the app API.  
- 17 apps (tiffin-apps): FIDO2 security key with passkeys, TOTP, age (X25519 and ML-KEM-768 hybrid), SSH (Ed25519 and an ML-DSA-44 + Ed25519 hybrid), OpenPGP card, PIV card, PQ Account (leanSPHINCS as ethereum/lean-sphincs specifies it, for an ERC-4337 account; used on Sepolia, including a swap on Uniswap), Ethereum PQ (an earlier version, for EIP-8141 frame transactions), Ethereum (following Ledger's protocol), Nostr signer, Password Manager, and more. The CTAP2, ML-DSA-44, leanSPHINCS, OpenPGP card and PIV code is my own with many optimizations.  
- Malicious app and its demo: 42 attacks, all stopped.  
- Computer side (tiffin, on PyPI): CLI and TUI, age-plugin-tiffin, tiffin ssh-agent, pairing, recovery phrase, backups, firmware updates, the PQ Account contract (Foundry).  
- Web (tiffin-web, tiffin.akuti.xyz): a WebHID manager that acts like the visual OS for Tiffin, sets it up, installs apps and runs their own sandboxed pages, the post-quantum account page (any EVM chain, with WalletConnect), the landing page, and about 100 pages of docs.  
- Board bridge: a least-privilege SSH gate that lets a remote build machine flash and test a Dabao plugged in somewhere else (more under AI usage).

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
