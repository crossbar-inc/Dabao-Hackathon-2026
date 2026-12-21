# Dabao Policy Signer

Built by **Petar Calic**

> A spending-policy Ethereum signer on the Dabao, proven in Lean, with the Baochip's own RTL formally checked down to the silicon.

[Code](https://github.com/petarcalic99/ethereum-app/tree/devcon8-workshop) · [Video](https://www.youtube.com/watch?v=H2Zk4cnMWb8)

**Tracks:** Signing (Ethereum), Verification, Countermeasures, Xous (Rust OS)  
**Chip features:** MMU / Xous, Crypto / Signing  
**Runs on:** Board and simulator

## The problem

A screenless hardware signer can't ask a human to review every transaction, so it either signs blindly or enforces rules itself. Those rules only protect you if the code and the chip under them are correct. The policy signer lets a Dabao act as an autonomous wallet with hard limits: a bot, a merchant terminal, a treasury hot wallet or an AI agent can spend within a budget, and anything beyond needs a physical press.

It's exciting because the Baochip is open down to the RTL. For the first time we could check the whole stack ourselves, from the spending rules in Rust to the silicon logic that stores the budget and the keys, instead of trusting a datasheet. We also found real issues in the chip along the way. It shows that open source plus formal verification makes deep security reviews possible for non-specialists.

## What it does

Problem. Hardware signers either ask a human to review every transaction or, like the Dabao burner we started from (Nicolas Bacca's), sign everything blindly. A screenless board needs rules it enforces itself, and those rules are only as trustworthy as the code and the chip under them.

Approach. We added a spending policy to the burner, running on Xous. The firmware decodes the exact transaction bytes it signs (ETH and ERC-20 transfer/approve). It enforces token and recipient allowlists, per-transaction caps, and budgets that include gas fees. The budgets are kept in the Baochip's one-way counters so they can't be rolled back. Anything above the automatic limits needs a physical button press, and config changes need a long press. Messages, permits, unknown calls and other chains are refused.

Because everything is open source, we verified the whole stack instead of trusting documentation:

Policy: proven in Lean on code translated automatically from the real Rust (Charon/Aeneas). It never crashes while decoding, charges exactly, signs without a press if and only if every rule holds, and has no sorry or extra axioms.  
Chip: 13 properties (H1–H13) checked with SymbiYosys on the Baochip RTL: one-way counters, key and data slot access control, the glitch sensors, TRNG health tests, the watchdog and the tamper mesh. Several are proven for all time. This found real issues, including a key-slot rule write the controller refuses that still changes the live access rules (F6). Each finding comes with a fix verified on a patched copy.

Working today. On a real Dabao board, 30/30 policy checks pass: button presses, counter charging, and refusals. 31/31 checks pass in the emulator, and all Lean proofs and chip checks are reproducible from the repo.

Next. Proofs that span many requests (the budget over a session), unbounded proofs for the counters, upstreaming the RTL findings, and isolating the keystore per app in Xous.

Our thesis: open source is the basis of security in the age of AI and formal verification. Thinking in properties and invariants let a non-hardware-expert verify a stack from policy to silicon.

## How it's made

Brought in: Nicolas Bacca's dabao-app-eth-burner (a Xous app that creates a seed on the chip and signs every USB HID request blindly), the shared common-eth-signer crate, xous-core, and the Baochip-1x RTL.

New, built during the hackathon:

policy-core: a pure Rust spending-policy crate covering transaction decoding, token and recipient allowlists, per-tx caps, and budgets that include fees.  
Lean proofs of 11 policy properties on code translated from the Rust by Charon/Aeneas.  
The burner now enforces the policy before signing. Budgets are held in the keystore's one-way counters, a debounced PB4 button handles approvals, and bootwait is switched off at boot.  
End-to-end tests: 31 checks in the emulator and 30 on a real board.  
chip-formal: a SymbiYosys harness with 13 properties (H1–H13) on the Baochip RTL. It produced 7 findings (F1–F7), with a fix patch verified for the rule-table hole.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
