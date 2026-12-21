# Dabao Hackathon 2026

Projects built on the Baochip Dabao board during the Dabao hackathon, sponsored by [CrossBar](https://crossbar-inc.com/pages/dabao-hackathon). Submissions closed on December 15, 2026, and the winners were announced on December 18, 2026.

The hackathon drew 60+ submissions. Below are the public projects that were submitted and accepted, with the winners first.

**Jump to:** [Winners](#winners) · [Hardware wallets and signers](#hardware-wallets-and-signers) · [Security keys, credentials and guards for AI agents](#security-keys-credentials-and-guards-for-ai-agents) · [Chip security and verification](#chip-security-and-verification) · [BIO and developer tools](#bio-and-developer-tools) · [Crypto apps](#crypto-apps) · [Computers, games and experiments](#computers-games-and-experiments)

Every project is open source and lives in its builder's own repository, under its own license. Each one has a page here with the builders' own description; the code, issues and stars belong in their repository.

## Winners

| Prize | Project | Built by | What it is | Links |
|---|---|---|---|---|
| 🥇 1st place | **[Tiffin](projects/tiffin/README.md)** | Akuti | A security key you install apps on: passkeys, SSH, smart cards, post-quantum Ethereum, each MMU-isolated with its own keys. No reflashing. | [Code](https://github.com/0xAkuti/tiffin) · [Video](https://vimeo.com/1255535094/87e7d73bed) · [Write-up](https://tiffin.akuti.xyz) |
| 🥈 2nd place | **[Trust Issues](projects/trust-issues/README.md)** | Debjit Bhowal | An Ethereum signer on the Dabao that proves the chain, simulates the transaction and enforces your rules before it signs | [Code](https://github.com/debjit-bw/dabao-hardware-experiments) · [Video](https://youtu.be/h6EaP8AlgPs) · [Write-up](https://github.com/debjit-bw/dabao-hardware-experiments/blob/main/DESCRIPTION.md) · [dabao.debjit.dev](https://dabao.debjit.dev) |
| 🥉 3rd place | **[Rovari NX](projects/rovari-nx/README.md)** | Armstrong Subero | Plug a VGA monitor, keyboard, mouse and USB flash drive into a Dabao and it boots a Unix like desktop OS that plays Doom. | [Code](https://github.com/ArmstrongSubero/rovari-nx) · [Video](https://www.youtube.com/watch?v=y2-sEDl0w3k) · [Write-up](https://github.com/ArmstrongSubero/rovari-nx/blob/main/docs/Rovari_NX.pdf) |
| 🏅 Special prize | **[baoscan](projects/baoscan/README.md)** | David Hulton | Our review of the physical security of the RRAM and test / jtag mode security | After disclosure |

## All projects

Grouped by topic. Click a name for the project's page.

### Hardware wallets and signers

| Project | Built by | What it is | Links |
|---|---|---|---|
| **[Trust Issues](projects/trust-issues/README.md)** | Debjit Bhowal | An Ethereum signer on the Dabao that proves the chain, simulates the transaction and enforces your rules before it signs | [Code](https://github.com/debjit-bw/dabao-hardware-experiments) · [Video](https://youtu.be/h6EaP8AlgPs) |
| **[Quazar Wallet](projects/quazar-wallet/README.md)** | Sagar Rana | PQ Hardware Wallet for post-PQAI Ethereum with Clear Signing | [Code](https://github.com/SoarinSkySagar/quazar-wallet) · [Video](https://youtu.be/KDN00G__g6E) |
| **[Light-Client Signer](projects/light-client-signer/README.md)** | Hum Qing Ze | A Dabao that checks the Ethereum chain itself before it signs. | [Code](https://github.com/Fishbiscuit/light-client-signer) · [Video](https://youtu.be/dW5T-o5ANYY) |
| **[Verity Signer](projects/verity-signer/README.md)** | Thomas Marchand | My attempt at the most paranoid hardware wallet possible: an open-source, formally verified post-quantum signer with minimal attack surface. | [Code](https://github.com/Th0rgal/verity-signer) · [Video](https://youtu.be/oIQAIC3iI-w) |
| **[Dabao Policy Signer](projects/dabao-policy-signer/README.md)** | Petar Calic | A spending-policy Ethereum signer on the Dabao, proven in Lean, with the Baochip's own RTL formally checked down to the silicon. | [Code](https://github.com/petarcalic99/ethereum-app/tree/devcon8-workshop) · [Video](https://www.youtube.com/watch?v=H2Zk4cnMWb8) |
| **[BaoBAB — Because “Are you sure?” isn't enough.](projects/baobab/README.md)** | Ang Teng Soon Paul | The hardware wallet that argues with you before you lose your crypto. Making good decisions easier and dangerous ones harder. | [Code](https://github.com/angyts/BaoBAB) · [Video](https://youtu.be/eA3RvBw0o3M) |
| **[Seedless Bitcoin MPC Signer](projects/seedless-bitcoin-mpc-signer/README.md)** | Prem Kumar Jerome | A seedless Bitcoin signer: 2-of-3 Shamir shares on Dabao boards and a browser. Any two sign; the whole key never exists. | [Code](https://github.com/BlockIndia-LLC/dabao-bitcoin-mpc-signer) · [Video](https://youtu.be/FEhZwUaNty0?si=1kLPhYq4qEozY-NU) |
| **[EitaSign](projects/eitasign/README.md)** | Valeriy Zamaraiev (Sureshot Labs) | Clear Signing of EVM transactions on Dabao | [Code](https://github.com/valeryz/eitasign) · [Video](https://youtu.be/Tl7aGWWbXqs) |
| **[witness](projects/witness/README.md)** | soumyadeep bhowmik | A hardware wallet that simulates your transaction on proven chain state, shows what really happens, and makes the chain enforce it. | [Code](https://github.com/soumyacodes007/witness) · [Video](https://www.youtube.com/watch?v=TnlYiTa1fTM) |
| **[FrostGuard](projects/frostguard/README.md)** | Eshan Das | A FROST threshold co-signer for Ethereum on open silicon: a hardware one-way counter makes nonce reuse, and key leaks, impossible. | [Code](https://github.com/Eshan276/frost-guard) · [Video](https://youtu.be/hnNMR834m_A) |
| **[pqready](projects/pqready/README.md)** | Daiwik Maheshwari | A post-quantum signer on open silicon: ML-DSA and ECDSA keys sealed in a Baochip dabao, unlocked by PIN and touch. | [Code](https://github.com/daiwikmh/pqready) · [Video](https://youtu.be/agXCk85O0OM) |
| **[Dabao SHRINCS Signer: counter-guarded post-quantum Bitcoin signing](projects/dabao-shrincs-signer/README.md)** | Rohan Dey | Post-quantum Bitcoin signing on open silicon: SHRINCS (BIP 363) on a Baochip, one-time keys guarded by a commit-before-sign counter. | [Code](https://github.com/hackable/dabao-shrincs-signer) · [Video](https://github.com/hackable/dabao-shrincs-signer/releases/download/demo/dabao-shrincs-demo.mp4) |
| **[TwinCatch](projects/twincatch/README.md)** | Kiyomi | A pocket address book that refuses to send money to a near-copy of an address you trust. | [Code](https://github.com/HackWithKiyomi/TwinCatch) · [Video](https://youtu.be/5wL9l3GqER0) |

[Back to top](#dabao-hackathon-2026)

### Security keys, credentials and guards for AI agents

| Project | Built by | What it is | Links |
|---|---|---|---|
| **[Tiffin](projects/tiffin/README.md)** | Akuti | A security key you install apps on: passkeys, SSH, smart cards, post-quantum Ethereum, each MMU-isolated with its own keys. No reflashing. | [Code](https://github.com/0xAkuti/tiffin) · [Video](https://vimeo.com/1255535094/87e7d73bed) |
| **[baohsm](projects/baohsm/README.md)** | Bryan Prather-Huff | An open hardware security module for the Baochip-1x, with a PKCS#11 module | [Code](https://github.com/bryandph/baohsm) · [Video](https://github.com/bryandph/baohsm/blob/main/docs/demo.md) |
| **[Fanguard](projects/fanguard/README.md)** | Sina Mahmoodi, Guillaume Ballet, Amin Talebi (Natural Intelligence) | Hardware-enforced protection for credentials on a developer machine | [Code](https://github.com/gballet/dabao-fanguard) · [Video](https://drive.google.com/file/d/164i9Q0zszeqQkf5JvcjpVmRutGBDGJiO/view?usp=sharing) |
| **[Signet](projects/signet/README.md)** | Hunter Fleischhacker | A physical desk firewall for AI agents: run agents at full speed while keeping production pushes and payments behind a button. | [Code](https://github.com/epicexcelsior/signet) · [Video](https://youtu.be/JGYX1iAIPYE) |
| **[Baoundary](projects/baoundary/README.md)** | Purvai Patil, Aditya Chakraborty | A Dabao that holds your AI agent's wallet key and signs only what your rules allow. Only its button, and its own screen, can loosen them. | [Code](https://github.com/purvaipatil/baoundary) · [Video](https://drive.google.com/drive/folders/1Enyv77gTeEzGKkgLujO_20c_7Km7-v3K?usp=drive_link) |
| **[Open Sim](projects/open-sim/README.md)** | Devang Gandhi, Aditya Godase, Om Salunkhe (Heisenbugs) | Open-source SIM authentication for private 4G/5G networks, with keys generated in open silicon. | [Code](https://github.com/adimail/open-sim) · [Video](https://youtu.be/Jjyoco0d8x4) |
| **[Humbled](projects/humbled/README.md)** | Hiro AH | Hardware SSH enclave on Baochip with 1P* visual approval and a wireless ESP32 BLE bridge. Your laptop can ask, the chip decides. | [Code](https://github.com/ideo-org/humbled) · [Video](https://youtu.be/w9eCtHI3tt8) |
| **[Dabaoski](projects/dabaoski/README.md)** | Matthew Fowle (Le Baoski) | Two-factor key that really ties the identities together! | [Code](https://github.com/rektide/dabaoski) · [Video](https://dabaoski.superbfowle.at/video) |
| **[VaultOS – Baochip Hardware-Backed Secure Storage System](projects/vaultos-baochip-hardware-backed-secure-storage-system/README.md)** | Pavani, Jayant Acharya (kramer's_kodes) | A Baochip-powered secure vault combining hardware cryptography, authenticated storage, tamper detection, and recovery. | [Code](https://github.com/Pavani3001/Dabao) · [Video](https://youtu.be/0hfPGX0yc64) |
| **[RiscClave](projects/riscclave/README.md)** | Akash Dubey | A RISC-V hardware security enclave exploring protected developer credentials and an isolated security boundary for untrusted software. | [Code](https://github.com/Akash6222/riscclave) |

[Back to top](#dabao-hackathon-2026)

### Chip security and verification

| Project | Built by | What it is | Links |
|---|---|---|---|
| **[bio-phantoms](projects/bio-phantoms/README.md)** | Aiman Malib | One C constant can freeze a Baochip BIO core, and the official check passes it. I mapped every case from the RTL and patched the check. | [Code](https://github.com/aimanmalib/bio-phantoms) · [Video](https://youtu.be/3dqI3_gtPzY) |
| **[BIO Tamper Mesh](projects/bio-tamper-mesh/README.md)** | Advait Andhale | An active tamper mesh on the Baochip BIO: touch, probe, bypass or cut the wires and the key in RRAM is zeroized. | [Code](https://github.com/advait87/biomesh) · [Video](https://youtu.be/ex_CTq7LG-4) |
| **[SafeSwap](projects/safeswap/README.md)** | Shri Zzz | Updates on probation: a BIO core watches each new version's heartbeat, auto-rolls back bad ones, and an RRAM counter blocks old versions. | [Code](https://github.com/shrixvxv-prog/safeswap) · [Video](https://youtu.be/uiNm0T4jjh8) |
| **[baoscan](projects/baoscan/README.md)** | David Hulton (sec.fail) | Our review of the physical security of the RRAM and test / jtag mode security | After disclosure |
| **[BaoSieve](projects/baosieve/README.md)** | Ajay B | A 4-core inline SPI flash security firewall on Baochip-1x's RV32E BIO coprocessor, verified in ASIC RTL and on physical Dabao A0 silicon. | [Code](https://github.com/AjayCSE29/BaoSieve) · [Video](https://youtu.be/m-a2xUGvqoI) |
| **[SeedSight](projects/seedsight/README.md)** | Ram Narayan | Your seed phrase, with a receipt: two judges check the Baochip's raw TRNG before a key exists, and any PC can audit it. | [Code](https://github.com/ramn36969-hub/seedsight) · [Video](https://youtu.be/V4C1ege6iN8) |
| **[SourceMatch](projects/sourcematch/README.md)** | Surya (Team Surya) | Reads every register of a real Baochip-1x and colours a live map of where the silicon matches its own published RTL. | [Code](https://github.com/SuryaXyz-art/SourceMatch) · [Video](https://youtu.be/0nF_4qqVlRg) |
| **[AEGIS-BIO: Verified Fail-Closed I/O Security Engine](projects/aegis-bio/README.md)** | JONGWON BAEK | Fail-closed UART/SPI security on BaoChip BIO, blocking unauthorized peripheral transactions with reproducible verification. | [Code](https://github.com/surfclaw/aegis-bio-hackathon) · [Video](https://youtu.be/CwMA5fSf-0c) |
| **[TRUSTPRINT](projects/trustprint/README.md)** | Sarang Chaudhari | TRUSTPRINT is a hardware security and silicon trust-verification platform that combines BIO interface analysis, waveform verification, memory-isolation testing, physical board telemetry, and cryptographically signed evidence. | [Code](https://github.com/sarangchaudhari635-oss/TRUSTPRINT) |
| **[GlitchGuard](projects/glitchguard/README.md)** | Sarang Chaudhari | An open-silicon security framework for observing, analysing, and responding to hardware faults on Baochip-powered systems. | [Code](https://github.com/sarangchaudhari635-oss/GlitchGuard) |

[Back to top](#dabao-hackathon-2026)

### BIO and developer tools

| Project | Built by | What it is | Links |
|---|---|---|---|
| **[bio2rtl](projects/bio2rtl/README.md)** | Shuntaro Ohno | Prototype on Baochip first. Generate FPGA/ASIC logic and discrete IC designs from BIO code, and identify suitable MCUs. | [Code](https://github.com/doraneko94/bio2rtl/tree/submission/hackathon-2026) · [Video](https://www.youtube.com/watch?v=G8dgRv0rvxQ) |
| **[biorun](projects/biorun/README.md)** | Armstrong Subero | A C and Python for the BIO core with one call. No BIO assembly or other tools needed. | [Code](https://github.com/ArmstrongSubero/dabao-biorun) · [Video](https://youtu.be/gAE9_nkLcaM) |
| **[BaoScope](projects/baoscope/README.md)** | Vihaan Patel | 8-ch logic analyzer + on-chip UART/I²C/SPI decoder built from the Dabao's BIO cores: 17.5 MS/s, CPU asleep, fully self-testing. | [Code](https://github.com/v1h44n17/baoscope) · [Video](https://www.youtube.com/watch?v=88yj7p8dNso) |
| **[TickTrace](projects/ticktrace/README.md)** | Anshit Raj | TickTrace reveals hidden timing problems when Dabao’s four BIO processors run in parallel and shows developers how to fix them. | [Code](https://github.com/anshitraj/ticktrace) · [Video](https://youtu.be/a_3Iw7k5ddU) |
| **[DabaoDev-BIOFuzz](projects/dabaodev-biofuzz/README.md)** | Harman Saini, Divya Tiwari (Team Zathura) | A Differential RISC-V fuzzer & shrinker for Baochip-1x BIO—verifies Python, Verilator bio-sim, and physical Dabao silicon. | [Code](https://github.com/harmansaini29/Dabao-Chip---Hackathon-Team-Zathura-) · [Video](https://youtu.be/8Nod8c4XdU8?si=RlcqyrN12hPKuUjL) |
| **[BaoPilot](projects/baopilot/README.md)** | Arpit Kumar | AI agents write Baochip BIO drivers; the chip's own open RTL checks every pulse and tells the agent what to fix. | [Code](https://github.com/Pseud0n1nja/baopilot) · [Video](https://youtu.be/SrSefrWS6Sk) |
| **[baogfx](projects/baogfx/README.md)** | Sagar Rana | Display driver + graphics library for the Baochip-1x | [Code](https://github.com/SoarinSkySagar/baogfx/) · [Video](https://youtu.be/-zdXZQ41P1w) |
| **[BIOScope](projects/bioscope/README.md)** | Harish Kotra | 4-ch BIO logic analyzer on Dabao: PicoRV32 capture, Xous stream, live EchoKit traces + trigger chirp. | [Code](https://github.com/harishkotra/BIOScope) · [Video](https://youtu.be/QLxtwWWYUPU) |

[Back to top](#dabao-hackathon-2026)

### Crypto apps

| Project | Built by | What it is | Links |
|---|---|---|---|
| **[BaoBid](projects/baobid/README.md)** | Sanskar Parab | Pocket hardware-wallet auction paddles: one press signs your bid on the Baochip-1x, one more pays the seller on Ethereum. | [Code](https://github.com/Madxfury/BaoBid) · [Video](https://youtu.be/abHl9x6TMtk) |
| **[Leafmark](projects/leafmark/README.md)** | manisai, manikanta (pup) | Verify a mined Zcash testnet receipt on physical Dabao hardware over USB, reject bit-flipped Merkle proofs, and confirm with a PB1 touch. | [Code](https://github.com/manisaigaddam/LeafMark) · [Video](https://youtu.be/zrVYHqDSzHY) |
| **[Piggy](projects/piggy/README.md)** | Dayitva Goel | A piggy bank that buys tokenized stock on Base when a real coin drops in. Each purchase needs a signature from the Baochip inside. | [Code](https://github.com/Dayitva/piggy) · [Video](https://youtu.be/IiLR9U_GZh4) |
| **[Dabao Cover Relay](projects/dabao-cover-relay/README.md)** | Ravi Shankar Bejini | Baochip’s BIO keeps wallet RPC traffic on a fixed schedule through bursts and host stalls. Tested in RTL and on a physical Dabao. | [Code](https://github.com/unspecifiedcoder/dabao-cover-relay) · [Video](https://youtu.be/SX2MunDT-Y4) |
| **[Glass-Order](projects/glass-order/README.md)** | Ashutosh Lakhera | A hardware-backed notary for private transaction ordering. Every accepted intent gets a signed receipt that anyone can verify, without trust | [Code](https://github.com/Isenvorv/Glass-Order) · [Video](https://youtu.be/8Fsun0-msFg) |
| **[Dabao Raffle](projects/dabao-raffle/README.md)** | Tobias Feucht | A raffle you don't have to trust: an open-source chip draws the winner with its own randomness and signs it, and anyone can verify it. | [Code](https://github.com/Darsolon/dabao-raffle) · [Video](https://youtu.be/3pMqLizDpPE) |

[Back to top](#dabao-hackathon-2026)

### Computers, games and experiments

| Project | Built by | What it is | Links |
|---|---|---|---|
| **[Bao ECU](projects/bao-ecu/README.md)** | Armstrong Subero | An open chip without a native CAN controller emulates one and becomes a car's ECU. A commercial tracker reads it as a production Toyota. | [Code](https://github.com/ArmstrongSubero/bao-ecu) · [Video](https://youtu.be/8prY95YsgJU?si=XmzvVaBNYLJlkEGo) |
| **[Rovari NX](projects/rovari-nx/README.md)** | Armstrong Subero | Plug a VGA monitor, keyboard, mouse and USB flash drive into a Dabao and it boots a Unix like desktop OS that plays Doom. | [Code](https://github.com/ArmstrongSubero/rovari-nx) · [Video](https://www.youtube.com/watch?v=y2-sEDl0w3k) |
| **[Dabao N64 Keychain](projects/dabao-n64-keychain/README.md)** | MULLER REBEYROL Marian | A Baochip-1x based keychain for N64 | [Code](https://github.com/marian-m12l/dabao-n64-keychain) · [Video](https://www.youtube.com/shorts/eWoegbco6p8) |
| **[Doomchip](projects/doomchip/README.md)** | Sagar Rana | Running doom on thee Baochip-1x | [Code](https://github.com/SoarinSkySagar/doomchip) · [Video](https://youtu.be/07I2N5J-NW4) |
| **[DotDuet](projects/dotduet/README.md)** | William Bannatyne (Webnomous, LLC) | Four BIO cores turn two amounts into synchronized Braille rows and flag only the changed digits, even when the input arrives in pieces. | [Code](https://github.com/webnomous/dotduet) · [Video](https://youtu.be/Lra8NisbPsg) |
| **[ChocoBao Notary](projects/chocobao-notary/README.md)** | Shreyas Mhatre | A tiny pocket computer and game console on the Dabao, plus a witness: an I/O core timestamps events, an isolated process signs them. | [Code](https://github.com/The-Shreyas-M/chocobao) · [Video](https://youtu.be/P5a4DR0Rv2Q) |
| **[ChaosBox](projects/chaosbox/README.md)** | Harish K | An interactive museum-grade playground on a Meta Portal powered by live physical randomness from Dabao’s TRNG. | [Code](https://github.com/harishkotra/chaosbox) · [Video](https://dev.to/harishkotra/building-chaosbox-turning-a-hardware-trng-into-a-museum-grade-touchscreen-installation-1n7i) |
| **[PALIMPSEST](projects/palimpsest/README.md)** | Mohammad Moiz Mohammad Yusuf Mulla | An artificial ecosystem where silicon constraints shape the survival, mutation, and evolution of digital organisms. | [Code](https://github.com/M0izz/PALIMPSEST) · [Video](https://drive.google.com/file/d/1szLCvbUziIeuualQb7eY0Ivr1zKc6rwC/view?usp=sharing) |

[Back to top](#dabao-hackathon-2026)

## About the hackathon

Builders worked on the Dabao board, which carries the open-silicon Baochip, using Xous, bare metal or their own toolchains; projects could run on the board or on the simulator. More about the event: [crossbar-inc.com/pages/dabao-hackathon](https://crossbar-inc.com/pages/dabao-hackathon).

If you built one of these projects and want something changed or your project removed, open an issue on this repository.
