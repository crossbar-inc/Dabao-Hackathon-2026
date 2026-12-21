# Humbled

Built by **Hiro AH**

> Hardware SSH enclave on Baochip with 1P* visual approval and a wireless ESP32 BLE bridge. Your laptop can ask, the chip decides.

[Code](https://github.com/ideo-org/humbled) · [Video](https://youtu.be/w9eCtHI3tt8) · [Write-up](https://humbled.ideomind.org)

**Tracks:** BIO I/O engine, Signing (Ethereum), Verification, Countermeasures, Xous (Rust OS), Tooling  
**Chip features:** MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board and simulator

## The problem

High-profile incidents like CoinDCX ($44M) and Binance ($6.3B) started at the exact same entry point: an engineer's workstation compromised through a fake job approach or trojanized software. It also feels personal. I have fielded fake podcast and coding-challenge repo invites, and my own laptop was once infected through an ordinary git pull when a teammate's machine poisoned our repository. Once malware lands on a developer's host, an SSH key sitting on disk or unlocked in ssh-agent is no longer safe.

Humbled solves that by making a compromised laptop stop being enough to steal keys or silently sign SSH sessions. The primary users are DevOps engineers, infrastructure operators, crypto custody teams, and security-conscious enterprises safeguarding production systems, customer data, and treasury assets. Other Dabao builders can also reuse the repo directly as a documented blueprint for standalone Xous processes, binary USB HID, RRAM Keystore persistence, and emulator CI.

What excites me most is programmable open silicon. Closed hardware tokens lock you into opaque vendor firmware, hardcoded lockout policies, and locked bootloaders that eventually become e-waste. With open RTL, Xous OS, a reprogrammable Slot 3, and a GPLv3 stack, organizations can audit everything down to silicon and compile custom anti-bruteforce logic directly on-chip (such as automatically blacklisting public keys after repeated failed requests) without waiting on a closed token vendor.

## What it does

Most major infrastructure breaches start on the same weak link: a developer's laptop holding an SSH private key on disk or in host RAM. Humbled v2 moves the entire Ed25519 signing authority out of the workstation and into a standalone Xous OS enclave on Baochip-1x.

It works with stock OpenSSH through a standard IdentityAgent socket (or Windows named pipe), so developers never need custom SSH wrappers. A thin local relay, humbled-agent, holds zero private keys and forwards requests over direct 64-byte USB-C HID or wirelessly over Bluetooth. To keep wireless attack surfaces away from the keys, we built a Dual-SoC split-trust setup where an ESP32 acts as an untrusted BLE GATT radio co-processor wired over 3.3V UART2 (PB13 and PB14 at 1M baud) to the Baochip-1x. Even if the ESP32 is compromised over the air, it cannot read private keys, forge signatures, or bypass monotonic one-way counters.

Instead of a blind button tap that malware can trick you into approving, every signature binds the exact SHA-256 payload digest to a live 1P* visual presence challenge. During one-time onboarding, you map four colors in your head to Up, Down, Left, and Right. On every login afterward, silicon strips the legend before sending a 16-hue character grid paired with a strictly monochrome keypad. Intermediate rounds evaluate in constant-time superposition and only collapse on the final round. Five wrong guesses escalate the challenge permanently from 2 to 30 rounds (5^30 combinations) with no time-based reset, while valid logins step the count back down exponentially.

Working today on real silicon: standalone Xous firmware (~1.2 MB apps.uf2), RRAM Keystore persistence via a Slot 199 hardware KEK that auto-unseals on boot without passphrase re-entry, live USB-C HID and wall-powered wireless BLE operation, a browser Rust WASM, WebHID, and Web Bluetooth app at app.humbled.ideomind.org, and hosted dabao-emu CI. Next, we plan to move every remaining throttle timer fully inside silicon, extend the same enclave to Passkeys and FIDO2, and port the 1P* grid onto CrossBar's Ostros E-Ink glass to close the untrusted host display boundary.

## How it's made

The only thing I brought in beforehand was an earlier 2025 concept paper exploring the 1P visual authentication idea, along with upstream xous-core and the Baochip SDK (following Nicolas's RailBao pattern for standalone Xous apps).

Everything running on silicon and end-to-end was built fresh for this hackathon. That includes extracting a standalone Xous enclave (apps-dabao/humbled-enclave) out of dabao-console after hitting USB CDC queue stalls and swapless SRAM limits, designing the 64-byte binary HMBL-HID v1 framing, and blind-debugging an 8-packet USB HID EP FIFO drop on physical silicon without a UART dongle by adding 5 ms inter-packet TX pacing. I also built the HB03 RRAM Keystore layer using a 32-byte TRNG hardware KEK in Slot 199 so rebooting auto-unseals SRAM with zero passphrase prompts, bridged UART2 cleanly alongside xous-log via keyboard_bouncer for the Dual-SoC ESP32 BLE stack, hardened 1P* with superposition, shadow PINs, and exponential escalation, built the stock OpenSSH agent and SvelteKit WASM/WebHID/WebBLE console, set up automated dabao-emu CI in GitHub Actions, and published full v1 and v2 security audits.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
