# BaoBAB — Because “Are you sure?” isn't enough.

Built by **Ang Teng Soon Paul**

> The hardware wallet that argues with you before you lose your crypto. Making good decisions easier and dangerous ones harder.

[Code](https://github.com/angyts/BaoBAB) · [Video](https://youtu.be/eA3RvBw0o3M) · [Write-up](https://github.com/angyts/BaoBAB/blob/main/README.md)

**Tracks:** BIO I/O engine, Signing (Ethereum), Verification, Countermeasures, Xous (Rust OS), Tooling, Other  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board

## The problem

I find it ironic that a sophisticated hardware wallet can protect a private key extremely well, yet still allow its owner to willingly sign a transaction that gives away their assets.

Security is not purely a cryptographic problem. It is also a human behaviour problem.

People become accustomed to clicking confirmation buttons. They ignore warnings, misunderstand permissions and sometimes make irreversible decisions without fully understanding the consequences. Simply asking “Are you sure?” is often not enough.

I wanted to build a hardware wallet that behaves more like a concerned companion than a passive signing device. One that vibrates, speaks, questions your intentions and makes particularly dangerous actions deliberately inconvenient.

At the same time, legitimate actions should be easy. Even something traditionally tedious, like restoring a twelve-word recovery phrase using physical buttons, can be made more pleasant through predictive input.

That is the philosophy behind BaoBAB: making good decisions easier and dangerous decisions harder.

The slightly ridiculous elephant is intentional. I hand-drew the artwork because I wanted the device to feel approachable, playful and personal rather than intimidating. Security does not always have to look serious to be taken seriously.

Potential users include everyday cryptocurrency holders, DeFi users, people learning about self-custody and developers interested in safer transaction authorization.

Personally, I was also excited by the opportunity to build something from the silicon upwards. This project allowed me to explore programmable I/O engines, embedded Rust, operating systems, hardware cryptography, electronics, blockchain protocols and human-centred design.

There is something incredibly satisfying about drawing a silly elephant, soldering together a collection of electronic components, writing software and eventually watching that little device sign a real Ethereum transaction.

BaoBAB is an exploration of how hardware, software and human behaviour can come together to create a more thoughtful security experience.

## What it does

BaoBAB is a defensive Ethereum hardware wallet with a rather opinionated, hand-drawn elephant living inside it.

Traditional hardware wallets protect private keys, but users can still willingly authorize dangerous transactions. BaoBAB explores a different approach: making legitimate actions easier and dangerous actions deliberately harder.

Built on Baochip-1x (Dabao), Xous and Rust, BaoBAB supports on-device wallet creation using hardware-generated entropy, predictive BIP39 recovery phrase entry, wrapped secret storage, wallet deletion and receiving-address QR codes. Wallet creation, restoration and deletion are performed using the physical device. I believe the 24 seed word restore function is also faster than any existing commercial wallets.

Its browser companion, BaoBabConn, communicates directly with Dabao using Web Serial. It prepares and simulates Ethereum transactions, decodes supported smart contract interactions and generates deterministic risk warnings without requiring a dedicated backend or AI service.

The device independently reconstructs the transaction, displays security-critical information on its e-paper screen and requires explicit physical authorization. The browser independently verifies the signed transaction before broadcasting it.

Dangerous operations, such as unlimited token approvals, trigger stronger haptic warnings, spoken warnings from the browser and additional physical confirmation. Users must release two buttons and deliberately confirm again; simply holding them continuously cannot satisfy both confirmation stages.

Dedicated BIO cores handle e-paper communication and physical button scanning. An accelerometer enables motion-based wake-up, while original elephant animations give the device a playful personality.

Native ETH transfers, ERC-20 transfers, token approvals and Uniswap V3 swaps have been physically demonstrated on Ethereum Sepolia, with successful transaction receipts available in the repository.

Future development would include more sophisticated transaction simulation, smart contract source-code analysis, additional blockchain applications, hardware cryptographic acceleration, on device audio, a custom PCB, 3D printed case and further security qualification.

BaoBAB is an experimental prototype, not a production-ready wallet. Its central idea is that security should protect people from dangerous decisions, not just protect their private keys.

## How it's made

BaoBAB was developed as a hardware and software prototype for this hackathon, using the existing Baochip-1x platform, Xous operating system and established open-source libraries as its foundation.

The project-specific work includes:

- Designing, soldering and assembling a physical hardware wallet prototype using Dabao, e-paper, a five-way joystick, four tactile buttons, an accelerometer and a haptic motor.  
- Developing BIO-based display and button-scanning drivers, including partial e-paper refresh and physical input handling.  
- Investigating hardware entropy, cryptographic acceleration, secret storage and peripheral communication through standalone hardware experiments.  
- Implementing an Ethereum wallet application in Rust, including wallet generation, predictive BIP39 recovery, wallet deletion, address derivation and receiving-address QR codes.  
- Implementing on-device transaction reconstruction, signing, risk-dependent physical authorization and rejection of unsupported signing requests.  
- Building BaoBabConn, a browser-based Vue application using Web Serial, Ethereum RPC simulation, local speech synthesis and independent signed-transaction verification.  
- Supporting native ETH transfers, ERC-20 transfers, token approvals and Uniswap V3 swaps.  
- Developing physical security countermeasures, including independent confirmation gestures, cancellation, haptic warnings and explicit activation of the Ethereum application.  
- Creating original hand-drawn elephant and baobab artwork, animations, a branded launcher and motion-based wake-up.  
- Refactoring firmware and browser architecture, developing regression tests, conducting a code audit and documenting security boundaries.  
- Producing reusable hardware diagnostics, benchmarks, build tooling and educational resources for future Baochip developers.

Existing components include Xous, the Baochip SDK, Rust cryptographic libraries, Vue, Vite, viem, Foundry and OpenZeppelin. These were integrated rather than reimplemented.

The project also generated three related repositories: baobab-hardware-tests, getting-started-baochip and bao-scope, containing hardware research, educational material and development tooling.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
