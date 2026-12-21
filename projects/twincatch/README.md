# TwinCatch

Built by **Kiyomi**

> A pocket address book that refuses to send money to a near-copy of an address you trust.

[Code](https://github.com/HackWithKiyomi/TwinCatch) · [Video](https://youtu.be/5wL9l3GqER0) · [Write-up](https://github.com/HackWithKiyomi/TwinCatch/blob/main/docs/architecture.md)

**Tracks:** BIO I/O engine, Verification, Countermeasures, Other  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board

## The problem

I used Claude Code (Anthropic) as a coding assistant. The idea and its rules (exact match passes, look-alike blocked, 3 s touch to add, a counter against old copies) are mine. I set up the Dabao, ran every test on the real board, found bugs while testing (for example the dashboard always attacking the same contact, and the board freezing after a restart) and recorded the demo.

Claude Code: searched the xous-core source to find the keystore, one-way counter, TRNG and BIO captouch APIs; drafted the Rust core, the Xous policy app, the console command and the Python tools from my design and ran the tests; diagnosed the Xous console freeze and the boot-wait behaviour; found sources for the attack statistics; and edited the demo video from my recordings. Nothing is claimed unless it ran on the physical board.

## What it does

The problem: address poisoning. An attacker generates an address whose first and last characters match someone you pay often, then sends you a tiny transfer so the fake sits in your history. Next time you copy an address from your history, you pay the attacker. A USENIX Security 2025 study counted 270 million attempts, 17 million people targeted and at least $83.8M lost on Ethereum and BNB Chain in two years; single victims lost $68M (May 2024) and about $50M (Dec 2025). People check maybe 8 of 40 characters, and the address book lives on the same PC the attacker can reach.

My approach: move the address book into the Baochip. Before paying, the PC asks the chip about the address:  
- exact match with a trusted contact -> TRUSTED  
- a near-copy of a contact (2+ matching characters at each end and 6+ in total, or 12 edits or fewer) -> BLOCKED  
- an unknown address -> NEW; saving it needs a 3-second hold on the touch pad, sensed by a BIO core.  
The book lives in RRAM keystore slots, signed with HMAC-SHA256 under a device key from the TRNG. Every change bumps a one-way counter, so restoring an old copy of the book is REFUSED. The firmware is two Xous processes: a USB-facing parser that turns text into one fixed binary message, and a policy process that owns the book, the counter, the key and the touch pad. The MMU keeps them apart, and everything fails closed.

Working today on a physical Dabao: TRUSTED for exact matches; BLOCKED for look-alikes of every contact; ADDED after a 3.0 s hold; CANCELLED when released early; REFUSED for an old copy (version 1 < counter 4); the chip's process list shows the two separate address spaces. There's also a PC tool, a live dashboard, an attacker script and a simulator. The Rust core has 23 passing tests.

Next: sign the transaction on the chip only after TwinCatch says TRUSTED; add a small display so the verdict doesn't depend on the PC; checksummed import and export of the book.

## How it's made

New, built during the hackathon (all of TwinCatch):  
- twincatch-core (Rust): the look-alike detector, the signed book format, the fixed binary request protocol and the decision engine, with 23 tests and a PC simulator.  
- twincatch-policy: its own Xous app that owns keystore slots 200-218, one-way counter 200, the TRNG device key and the BIO touch hold.  
- The "twin" command inside dabao-console, which only parses and forwards one fixed message to the policy process.  
- PC side in Python: a CLI, a board helper that finds, boots and flashes the Dabao, a paced serial link that works around a Xous console freeze on fast input, a live web dashboard and an attacker script.  
- An install script for xous-core, the docs and the demo video.

Brought in: Xous OS and dabao-console, the Keystore / one-way counter / TRNG services, bio_lib captouch and the cargo xtask build.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
