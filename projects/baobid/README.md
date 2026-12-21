# BaoBid

Built by **Sanskar Parab**

> Pocket hardware-wallet auction paddles: one press signs your bid on the Baochip-1x, one more pays the seller on Ethereum.

[Code](https://github.com/Madxfury/BaoBid) · [Video](https://youtu.be/abHl9x6TMtk) · [Write-up](https://drive.google.com/file/d/1XdLMVv5WrmAKabwzVZ3adZeKMU5omXDe/view?usp=drive_link)

**Tracks:** BIO I/O engine, Signing (Ethereum)  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board

## The problem

Live auctions still run on trust. A raised hand can't be proven, two bids that land together start an argument, and the auctioneer has to trust that the winner will actually pay. Payment is chased afterwards by hand, and bidders who want privacy have to give their name to the room or send a stranger to bid for them. Online bidding apps fix some of this, but they put a phone, an account and a pop-up between the bidder and the moment, and the bidder has to trust the app's server.

BaoBid fixes this at the paddle itself. Every bid is a signature from a chip in the bidder's hand, for exactly the price on its own screen. Bids are judged by when they arrive, the hammer is recorded on-chain, and the winner pays the seller with one more press. Nobody in the room learns who is bidding.

Who it's for: auction houses selling art, antiques and collectibles; charity galas, where speed and trust matter; and the bidders themselves, especially collectors who want to bid without being seen.

Why it excites me: the Baochip is open silicon. Bidders don't have to take a vendor's word that the device signs only what it shows. The firmware, the crypto engines and the chip's design can all be checked. For the first time, the auction paddle can be a real hardware wallet you can verify, not just a piece of wood.

## What it does

At an auction in Mumbai I watched two paddles go up at almost the same moment, and nobody could say who was first. One bidder got the lot, the other walked out unhappy, and payment was settled later on paper. Live auctions still run on raised hands and trust.

BaoBid replaces the paddle with a TAG: a pocket hardware wallet built around the Dabao (Baochip-1x). On first boot the TRNG seeds a secp256k1 key that lives in on-chip RRAM. Since firmware 13 it sits in a machine-mode vault behind the MMU: the auction code can ask for a signature but cannot read the key (on TAG 1, a probe read of that page halts with a load page fault). The OLED shows the lot and the exact next bid. One press of the physical BID button and the PKE signs an EIP-712 Bid(lotId, amountWei) in about 7 ms, with Keccak-256 on the hash engine. A BIO core counts every press on its own clock as a second witness to the CPU. The firmware also protects the owner: a 0.05 ETH cap, payment only for the exact price won, capped gas, and only to the contract address built into it.

A XIAO ESP32-C3 relays the Dabao's UART over Bluetooth LE to an ESP32 gateway, which runs the clock and accepts bids strictly in arrival order (11-89 ms from press to YOU LEAD). At the hammer, the winning signed bid goes to my BaoBidAuction contract on Sepolia, which checks the signature. The winner presses BID once more and the TAG pays the seller from its own wallet. Owners claim a TAG by tapping its NFC sticker; the chip signs the claim, and the room only ever sees "TAG 1".

Working today: two TAGs and a gateway in 3D-printed enclosures, a live website, a verified contract, and CI that builds the firmware and checks the TAG's Ethereum code against eth-account (641 checks). In the demo, Lot 30 took 18 signed bids, sold for 0.0028 ETH, and TAG 1 paid on-chain 12 seconds after the hammer.

Next: move the key into the Baochip's hardware key slots, give the BIO cores their own access filter from machine mode, support more TAGs per gateway, and pilot BaoBid with a real auction house.

## How it's made

New, built solo during the hackathon:  
- TAG firmware for the Dabao, in C: TRNG key generation, the key kept in RRAM, EIP-712 bid and claim signing and EIP-1559 payment signing on the PKE, Keccak-256 on the hash engine with a boot self-test, spending limits enforced on the chip, BID button handling, LED and every OLED screen.  
- An MMU vault, as a patch to the Dabao SDK: the key and owner record live in machine mode and the auction code cannot read them. Proven on TAG 1 with a probe build whose read of the key page faults.  
- A BIO core program, written in RISC-V machine code, that counts every BID press as a second witness to the CPU.  
- My own Ethereum code in plain C (ethcore.c): Keccak-256, EIP-712, EIP-1559 and ERC-8213 check codes, checked against eth-account in CI (641 checks).  
- XIAO ESP32-C3 firmware bridging the Dabao's UART to Bluetooth LE.  
- ESP32 gateway firmware: auction clock, arrival-order bid queue, OLED, LEDs and buzzer.  
- A drawing engine for both OLEDs (5x7 font, animations), shared byte for byte by the TAG and the gateway.  
- BaoBidAuction smart contract (Solidity 0.8.28, no external libraries), deployed and verified on Sepolia.  
- Auctioneer console and settlement tools in Python.  
- Website (baobid.vercel.app): live auction room, admin panel, lots, TAG wallets and NFC tap-to-claim.  
- CI: firmware builds (plain and MMU vault) and the full test suite.  
- Hardware: wiring, circuit diagrams, CAD and 3D-printed enclosures for two TAGs and a gateway.

Brought in (existing tools, not my code):  
- Dabao C SDK (pinned version) and the RISC-V GCC toolchain.  
- Arduino ESP32 core with its Bluetooth LE library.  
- Next.js, React, Tailwind and viem for the website; Neon for its database.  
- web3.py, eth-account and pyserial for the laptop tools and tests.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
