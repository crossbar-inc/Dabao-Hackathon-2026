# Piggy

Built by **Dayitva Goel**

> A piggy bank that buys tokenized stock on Base when a real coin drops in. Each purchase needs a signature from the Baochip inside.

[Code](https://github.com/Dayitva/piggy) · [Video](https://youtu.be/IiLR9U_GZh4) · [Write-up](https://github.com/Dayitva/piggy/blob/main/docs/BUILD.md)

**Tracks:** BIO I/O engine, Signing (Ethereum), Xous (Rust OS)  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing, Other  
**Runs on:** Board

## The problem

Tokenized stocks made it possible for a contract to buy a share of a company for a few cents. I wanted to connect that to the most familiar saving habit there is: a child dropping a coin in a jar.

The problem is that anything bought on-chain is triggered by software, and software can be told to lie. If a grandparent promises a dollar of stock for every coin their grandchild saves, something has to vouch for the coin. A chip that generates its own key and signs a count that only goes up is a small, cheap way to let a real-world act authorise a payment by someone who isn't there.

Users: families who want pocket money to turn into long-term savings, relatives abroad who want to take part, and schools or savings programmes that match what children put in. More broadly, the same pattern works for any sponsored physical action, such as a donation box or a recycling machine.

What excites me is that the trust sits in an open chip I can inspect, and that the rest of the system (the radio, the relay, the web page) can be cheap and untrusted because of it.

## What it does

Piggy is a cardboard piggy bank with a Dabao inside. Drop a real coin in the slot and a smart contract on Base buys tokenized stock for the pig's owner. The money comes from sponsors: family or friends who pledge dollars per coin from a web page, each in a stock they choose.

The problem is trust. A sponsor who isn't in the room needs to know a coin really dropped before their money is spent. The Baochip is that proof.

How it works: the coin bridges two foil contacts on a ramp. One BIO core sleeps until that pin sees an edge, then pushes a timestamp to the main CPU, so no coin is missed while Xous is busy. The firmware, a Rust app on Xous, increments a count stored in RRAM and signs the new running total with a secp256k1 key. That key was generated on the chip from its hardware random generator. A second BIO core bit-bangs a one-way serial line to an ESP32, which is only a Wi-Fi radio and holds no key. A relay submits the signed total to the PiggyBank contract, which recovers the signer and pays only if the total is higher than the last one it saw. Lost, repeated or reordered messages can't cause a double purchase.

Working today: the full path on real hardware, from coin to on-chain purchase in about 20 seconds, with over 200 coins counted. It runs on Base Sepolia with stand-in stock tokens, since the real ones exist only on mainnet. Sponsors can pledge and gift from a public page, and the pig plays a sound when they do.

Honest limits: signing is done in software on the chip, not on its crypto accelerator. The board runs a developer-signed image, so someone holding it could load other firmware. Two optional hardening modes are written but switched off: keeping the count in the chip's one-way counters, and wrapping the key with the chip's key store.

Next: a coin-timing check in the BIO core to reject taps that aren't coins, a production-signed image so the key is bound to this firmware, and a mainnet deployment through the Aerodrome adapter already in the repo.

## How it's made

Everything in the repo is new:

- Dabao firmware (Rust on Xous): two BIO programs (coin latch, serial link and tone), key generation, signing, persistent coin count, a USB serial command set, a self-test, and the two optional hardening modes.  
- PiggyBank.sol on Base: signature check, sponsor pledges per stock, gifts, owner limits, with 35 Foundry tests, plus an Aerodrome swap adapter tested against a mainnet fork.  
- ESP32 radio firmware: forwards signed totals over Wi-Fi, drives the buzzer and lights.  
- A hosted relay and a live web page, with end-to-end and UI tests.  
- A build guide and wiring diagram.

Brought in: upstream xous-core (unmodified, pinned to one commit), the k256 and sha3 Rust crates, viem and Foundry.

Repo: https://github.com/Dayitva/piggy  
Live pig: https://piggy-relay.vercel.app

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
