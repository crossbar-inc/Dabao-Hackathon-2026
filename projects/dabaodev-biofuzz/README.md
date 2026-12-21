# DabaoDev-BIOFuzz

Built by **Harman Saini, Divya Tiwari** (Team Zathura)

> A Differential RISC-V fuzzer & shrinker for Baochip-1x BIO—verifies Python, Verilator bio-sim, and physical Dabao silicon.

[Code](https://github.com/harmansaini29/Dabao-Chip---Hackathon-Team-Zathura-) · [Video](https://youtu.be/8Nod8c4XdU8?si=RlcqyrN12hPKuUjL) · [Write-up](https://github.com/harmansaini29/Dabao-Chip---Hackathon-Team-Zathura-/blob/main/docs/BIO_Check_Cumulative_Guide.md)

**Tracks:** BIO I/O engine, Verification, Tooling  
**Chip features:** BIO cores, MMU / Xous  
**Runs on:** Board and simulator

## The problem

Open-source software on opaque silicon still leaves a hardware trust gap—and even when chip RTL is open, manual unit tests and static errata scanners only catch failure modes someone already thought to check.

Because Baochip-1x publishes both its Verilog/VHDL and `bio-sim`, we wanted to demonstrate what open silicon uniquely enables: automated differential fuzzing directly across a software oracle, Verilator RTL simulation, and physical silicon without NDA barriers.

Who this helps:  
- Silicon and RTL engineers verifying BIO behavior and errata boundaries against real compiled machine code.  
- Xous / BIO firmware and toolchain developers (`ziglang`, `bio-loader`, `dabao-console`) catching compiler-to-silicon edge cases early.  
- Hardware-wallet and enclave builders who want empirical confidence that bare-metal RISC-V payloads behave identically in simulation and on the physical die.

Seeing the exact same 1-instruction minimal repro (`0x2c4a3698 XOR 0x5dfbd3d1`, `lui` with bits 19:15 == 20 / `x20`) produce a mismatch in `bio-sim` and reproducibly stall BIO Core 0 at PC `0x14` (`DBG_Core0: 14`) on real Dabao silicon—while `CONTROL` passes 5/5—proves how quickly automated shrinking turns random fuzzing into actionable hardware diagnostics.

## What it does

DabaoDev BIOFuzz (powered by bio_check.py and scripts/run_phase2_board.py) is an automated differential RISC-V fuzzer and test-case shrinker for the Baochip-1x Dabao BIO co-processor (4× PicoRV32 @ 700 MHz).

How it works:  
1. Generates random 32-bit RISC-V integer ALU instruction sequences across 11 operations (add, sub, xor, or, and, sll, srl, sra, slt, sltu, mul).  
2. Emits bare-metal C/inline-assembly programs with unique FIFO0 framing markers (0xB1000000 | (run << 8) | i) and compiles them via ziglang==0.15.2.  
3. Executes the compiled binary in the open-source Verilator RTL simulator (bio-sim) and on physical Dabao hardware (Xous v0.10.2-240-g19bdc4672), comparing all returned FIFO0 words against Python's 32-bit reference model.  
4. Greedily shrinks any mismatch down to a minimal failing instruction sequence.

What's working today (verified on both bio-sim and physical Dabao B0PVTG):  
- Simulator fuzzing (bio-sim 7e9c961): A 50-round run (300 sub-programs, --seed 1) produced 271 PASS and 29 mismatches, automatically shrunk to a 1-instruction repro: 0x2c4a3698 XOR 0x5dfbd3d1 (python=71b1e549 vs. sim=2c4a3549).  
- Physical silicon (--repro-5x on COM4): After patching xous-core's `bio rx` readout and pacing USB CDC commands at 30 ms/byte while `echo=true`, our CONTROL case (0x11111111 XOR 0x5dfbd3d1) passed 5/5 (4ceac2c0) across Python, bio-sim, and real silicon. The FAILING case emitted marker b1000600 and stalled BIO Core 0 at DBG_Core0: 14 (immediately after `lui t0, 181411`, where bits 19:15 == 20 / x20, outside our reading of the documented x16..x19 errata).  
- 36/36 deterministic unit tests pass on Windows and WSL2.

What we'd build next:  
Operand bit-pattern shrinking, multi-core (cores 0–3) and branch/load-store/GPIO differential fuzzing, and upstreaming the `bio rx` readout and USB echo-pacing fixes.

## How it's made

What we brought in / upstream:  
- Core starter fuzzer script (`bio_check.py`, kept verbatim for baseline reproducibility) and external upstream repositories (`baochip/bio-sim` at `7e9c961`, `betrusted-io/xous-core` at `19bdc4672`, and `baochip/bio-loader` at `a827a3c`).

What we built new during the hackathon:  
1. Cross-OS Differential & Hardware Runner (`scripts/run_phase2_board.py`): Windows-to-WSL2 bridge that compiles/runs `bio-sim` in WSL2, drives Windows serial/loader workflows, and executes the `--repro-5x` (5× CONTROL + 5× FAILING) hardware matrix with structured JSON/log capture.  
2. Xous Firmware Patch (`patches/xous-core-bio-rx.patch`): Updated `apps-dabao/dabao-console/src/cmds/bio.rs` so `bio rx` returns `{:08x}` FIFO0 words over the serial console buffer and exits `'rx_loop` cleanly on timeout; built (`cargo xtask dabao dabao-console`) and flashed `loader.uf2`, `xous.uf2`, and `apps.uf2` onto physical Dabao silicon (`B0PVTG`).  
3. USB CDC Echo-Collision Workaround (`--single-session`): Diagnosed `usb-bao1x` multi-byte serial freezes when `echo=true` and added 30 ms/byte pacing for `bio ready` / `bio echo_off`, enabling reliable repeatable hardware runs.  
4. Verification Suite & Documentation (`tests/`, `UPSTREAM_COMMITS.md`, `logs/`, `docs/`): 36 deterministic unit tests, pinned toolchain/artifact hashes, and complete simulator + physical board logs.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
