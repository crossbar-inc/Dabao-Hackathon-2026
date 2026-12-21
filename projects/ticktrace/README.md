# TickTrace

Built by **Anshit Raj**

> TickTrace reveals hidden timing problems when Dabao’s four BIO processors run in parallel and shows developers how to fix them.

[Code](https://github.com/anshitraj/ticktrace) · [Video](https://youtu.be/a_3Iw7k5ddU) · [Write-up](https://anshitraj.github.io/ticktrace/)

**Tracks:** BIO I/O engine, Verification, Tooling  
**Chip features:** BIO cores, Crypto / Signing, Other  
**Runs on:** Board and simulator

## The problem

The most dangerous bug is sometimes the one that still says PASS.

During one of my experiments, four processors were supposed to read the letters P, A, S and S from a shared queue. The result appeared perfectly correct. It spelled PASS.

But when I tracked the identity of each individual item, I discovered that two processors had received the same S, while the final S was still sitting in the queue.

The output looked correct. The execution was wrong.

That moment became the reason I built TickTrace.

Developers working with parallel processors can struggle to understand failures that happen within a single hardware clock cycle. Traditional debugging tools often show the final result without revealing how the processors interacted.

TickTrace makes those interactions visible, reproducible and understandable.

It can help embedded developers investigate timing problems, hardware engineers compare silicon against their designs, and students understand parallel processing through real experiments.

What excites me most is that the board and the simulated design agreed across all 3,120 tested configurations, while the behavior still challenged what a programmer might reasonably expect.

I wanted to build something that helps people understand the chip itself and gives future developers a better way to build reliable applications on it.

## What it does

Four processors finished writing. Only one message arrived. The queue had enough room for all four.

Where did the other three go?

TickTrace is an open-source hardware investigation tool that lets developers explore what happens when multiple BIO processors access shared resources at exactly the same time.

I started with a physical Dabao A0 board and a simple experiment. Each processor would write its own ID into a shared queue and independently confirm completion. All four reported finishing, yet only one ID survived.

I tested 3,120 different configurations twice on real hardware. In each sweep, 2,080 configurations lost at least one message. Every observed queue matched the published RTL simulation. TickTrace found and verified an alternative timing arrangement for every failing configuration.

The smallest reproduction required just two processors and an empty queue. Delaying one write by a single instruction restored both messages.

To demonstrate the real-world implications, I built a temperature monitoring application using four sample readings. Two exceeded the safety threshold, but simultaneous writes caused both warnings to disappear. Across 256 timing configurations on physical hardware, 184 missed at least one warning.

TickTrace also includes a custom BIO program editor, interactive timing visualizations, downloadable hardware evidence and a Solana Devnet signature verifier running on the board's RISC-V CPU.

The physical board tells us what happened. BIO-sim lets us look inside the circuit to understand why.

Anyone can explore the recorded experiments offline, reproduce them on compatible hardware or write their own BIO programs.

## How it's made

I built TickTrace from scratch during the hackathon, including the board firmware, hardware experiments, verification tools and interactive web application.

The main components I built are:  
- Custom firmware that communicates with a physical Dabao board over USB.  
- A four-core BIO experiment engine that controls when individual processors read and write shared data.  
- An automated verification system that tested 3,120 hardware configurations twice and identified 2,080 configurations with missing messages per sweep.  
- A tool that reduces unexpected behavior to the smallest reproducible experiment and verifies alternative timing arrangements.  
- A custom BIO program editor supporting 19 RISC-V operations.  
- A temperature monitoring demonstration showing how timing can silently suppress important warnings.  
- An interactive 3D board visualization and browser-based hardware laboratory.  
- A Solana Devnet verifier that checks real transaction signatures on the physical board and detects a single-bit modification.  
- Offline applications that allow judges and developers to independently explore recorded hardware results without owning a board.

I used the existing Dabao SDK, published BIO RTL, BIO-sim, Verilator and cryptographic libraries as foundations. The experiments, analysis, application, firmware integration and verification workflows were developed during the hackathon.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
