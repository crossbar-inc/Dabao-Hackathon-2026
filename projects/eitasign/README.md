# EitaSign

Built by **Valeriy Zamaraiev** (Sureshot Labs)

> Clear Signing of EVM transactions on Dabao

[Code](https://github.com/valeryz/eitasign) · [Video](https://youtu.be/Tl7aGWWbXqs) · [Write-up](https://eitanotes.substack.com/p/a-wallet-that-runs-your-transaction?r=9s2g6&utm_campaign=post&utm_medium=web&showWelcomeOnShare=true)

**Tracks:** Signing (Ethereum), Verification, Tooling  
**Chip features:** MMU / Xous, Crypto / Signing  
**Runs on:** Board

## The problem

I don't like that clear signing goes in the direction of maintaining large centralized databases of contracts requiring protocol developers to keep sync'ed to Trezor, Ledger etc.

Having the whole EVM inside a tiny crypto wallet is the way to go, it was just thought impossible. EitaSign proves otherwise.

## What it does

EitaSign approaches the problem of Clear Signing on crypto wallets by brining a whole EVM light client onto the Dabao silicon.

I ported https://eita.run onto RV32, and made it simulate the pending transactions on the device itself, and show the result to the user.  The user can observe the chain state changes in a readable way on the device itself.

Alternatives are showing either an obscure hash (blind signing), or maintain registries of contracts to be able to recognize transactions by their calldata, and requiring protocol developers to maintain the databases of calldata patterns etc.

EitaSign, in contrast, requires minimal maintenance, as it just shows which tokens would move which way, regardless of what the transactions really does.

## How it's made

Mainly ported https://eita.run onto RV32.  Eita is a Lean-specified EVM, that at this point replays Ethereum and Arc blockchains, and more are pending.

Because of its formal specification, it is malleable and amenable to refactorings, rewrites, while correctness is guaranteed.

Beacause the device itself doesn't see the network, it needs a witness of chain state, which EitaSign can verify on dabao.  This witness is also built - it is a service that runs on the host, and provides proofs of chain state relevant to the transaction being signed.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
