# Dabao Cover Relay

Built by **Ravi Shankar Bejini**

> Baochip’s BIO keeps wallet RPC traffic on a fixed schedule through bursts and host stalls. Tested in RTL and on a physical Dabao.

[Code](https://github.com/unspecifiedcoder/dabao-cover-relay) · [Video](https://youtu.be/SX2MunDT-Y4) · [Write-up](https://unspecifiedcoder.github.io/dabao-cover-relay/demo.html)

**Tracks:** BIO I/O engine, Countermeasures  
**Chip features:** BIO cores  
**Runs on:** Board and simulator

## The problem

Encryption protects the request contents, but an observer can still see when a wallet goes from quiet to busy. I wanted to test whether the same chip could keep the wire schedule steady even when the host stops halfway through a request. Wallet clients and privacy relays could use a fixed-schedule first hop to reduce this timing and size leak. In this prototype, shaping costs about 4.25 times as many wire bytes in the nominal RTL burst, and the scope is one outbound link over 24 slots.

## What it does

Cover Relay tests whether an observer can spot wallet activity from the timing and size of an encrypted outbound link. A Baochip BIO core retains partial records in local memory and emits one 112-byte frame per slot. If a request is incomplete, the core sends an authenticated cover frame. The receiver opens the frames with a public test key and checks the original requests against a local RPC mock.

The direct baseline shows the burst. In RTL, the shaped runs matched across 2,736 measured frame-start, frame-end, and rising-strobe timestamps, and all seven nominal reads were recovered. Moving the last scheduled input write by 16 fast cycles moved recovery from slot 5 to slot 6 while preserving those timestamps. On the physical Dabao, four cover slots passed while the host paused partway through a request. Read 1 was recovered in slot 8. This bench uses USB-paced 3.072-second slots and on-chip GPIO readback.

## How it's made

I built the BIO transmitter, a shaped and direct RTL comparison, a physical-board stress replay, and an offline interactive demo. The repository includes raw captures, a timing checker, and a single command that reruns the RTL cases and verifies the archived board captures. A separate test sweeps the boundary where a partially staged read gets deferred by one slot.

I used the existing Baochip BIO-sim RTL and harness, its BIO C toolchain, and the Xous BIO console as foundations. Upstream links and pinned revisions are in the README.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
