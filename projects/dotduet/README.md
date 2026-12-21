# DotDuet

Built by **William Bannatyne** (Webnomous, LLC)

> Four BIO cores turn two amounts into synchronized Braille rows and flag only the changed digits, even when the input arrives in pieces.

[Code](https://github.com/webnomous/dotduet) · [Video](https://youtu.be/Lra8NisbPsg) · [Write-up](https://github.com/webnomous/dotduet/blob/main/PROTOCOL.md)

**Tracks:** BIO I/O engine, Tooling  
**Chip features:** BIO cores  
**Runs on:** Simulator

## The problem

When two readings disagree, a reader should be able to check the changed place without remembering a whole line of digits. A late second reading can also leave mismatched rows on a display. DotDuet updates both rows at once and keeps the change marker outside the Braille text. The proposed use is comparing machine-read amounts with a reference in a bookkeeping or document review tool. We have not yet tested the interface with readers or physical hardware.

## What it does

An OCR test on a fictional invoice changed 131.75 to 431.75. What if someone could compare both readings by touch and find the one digit that changed?

DotDuet is a simulator prototype for a two-row Braille panel. Feed the BIO a pair of tagged decimal readings. Core 0 checks the digits and pairs the tags. Cores 1 and 2 independently turn their readings into six-dot Braille. Core 3 marks changed columns on a separate rail, waits for both rows and clocks out all three lanes. One latch makes the pair visible together. If a second reading never arrives, the previous pair stays put.

The interesting part was the second frame. Simultaneous event writes could leave a worker out of step. A readiness token now passes from one worker to the other, and a single core clears the shared start signal. Snapping outputs to the same BIO clock divider made the bit interval exactly 256 cycles in the reference run.

Our Python decoder independently checked the GPIO output of the unmodified Baochip RTL simulator across 525 runs and 1,591 completed comparisons. The repository includes a replay and a command to try your own numbers. Next we'd connect a physical display driver and work with Braille readers to evaluate the change rail.

## How it's made

Webnomous built four original RV32I programs, a small Python assembler, the tagged word format, a GPIO trace decoder, a repeatable test bench and a browser replay during the event. Baochip's existing BIO-sim provides the Verilator harness, chip RTL and independent instruction scan. The example numbers come from our earlier OCR experiment. We used the simulator only.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
