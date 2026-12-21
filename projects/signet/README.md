# Signet

Built by **Hunter Fleischhacker**

> A physical desk firewall for AI agents: run agents at full speed while keeping production pushes and payments behind a button.

[Code](https://github.com/epicexcelsior/signet) · [Video](https://youtu.be/JGYX1iAIPYE)

**Tracks:** BIO I/O engine, Verification, Xous (Rust OS), Tooling  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board

## The problem

I want an AI agent to fix an issue and write code without handing it a token that can push anything it wants. Chat confirmation pop-ups train you to click approve on autopilot and leave you guessing which commit actually shipped. I built Signet for developers who want that final check off the screen and on their desk. Turning a real dial through the exact repo, branch, and commit hash before holding OK, or flipping a red STOP switch, makes every outbound action deliberate.

## What it does

Signet puts a CrossBar Dabao between a sandboxed AI agent and outbound actions. The agent runs inside a Linux bubblewrap sandbox with no credentials. A trusted host gateway holds the tokens and blocks writes until Dabao returns a valid signature.

In the live breadboard demo, OpenCode reads a GitHub issue, writes code, and requests a push. Local Kev (0.8B) scores the risk, but gateway policy only lets Kev raise scrutiny and never waive human sign-off. On Dabao's OLED, I turn the rotary dial through all 5 review pages to inspect the repo, branch, and commit hash, then hold OK. Dabao signs the exact action digest with software secp256k1 using an on-chip keystore key. The gateway checks that signature against the board's pinned public key before pushing. Three more live trials show the physical red STOP switch cancelling a pending push, a host-signed Solana Devnet transfer waiting for dial-and-OK approval before finalizing, and a live webhook waiting for the same sign-off.

You can verify the saved December 12 OpenCode receipt offline with the Python verifier. The real commit passes; passing --try-commit 0000... exits 1.

On silicon, a 274-byte BIO Core 0 program decodes the rotary dial at 20 kHz with 16-sample debounce. Against the open Baochip-1x RTL at 10 MHz, a 4-sample decoder rejects contact bounce that trips a 1-sample build early. Xous MMU separates USB parsing from signing over bounded IPC, the on-chip keystore holds the receipt key, and a one-way RRAM counter tracks x402 test spend caps across reboots.

## How it's made

Newly built during the hackathon:  
- Exact-action signing protocol binding approvals to exact repo, branch, force flag, and commit hash, plus webhook and transfer digests.  
- 274-byte BIO Core 0 quadrature dial decoder and 10 MHz Baochip-1x ASIC RTL bounce simulation comparing 4-sample vs 1-sample debounce.  
- Dabao physical review UI: SSD1309 OLED 5-page inspector, rotary dial navigation, Hold OK / Deny controls, and physical red STOP switch handling.  
- MMU-separated Xous USB-comms and vault processes over bounded IPC, plus the compiled and simulated PID-scoped keystore/RRAM lock patch (key 140, counter 129).  
- Local Corigine USB driver patch preserving caller IRQ masks and pending events around CDC writes so OLED telemetry frames stay intact.  
- Linux bubblewrap sandbox, trusted host gateway (signet-proxy) with simulator mode, Mission Control UI, local Kev escalation hook, independent Python receipt verifier, 3D-printed fit-prototype CAD, and bench scripts.

Reused (under original upstream licenses):  
- CrossBar Dabao hardware and open Baochip-1x RTL and design files.  
- Upstream Xous OS, Baochip HAL crates, and the upstream Corigine USB driver (kept distinct from Signet's local IRQ-preservation patch).  
- Software secp256k1 libraries, Linux bubblewrap, OpenCode, and the local Kev (0.8B) model.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
