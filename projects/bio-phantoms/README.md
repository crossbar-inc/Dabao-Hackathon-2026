# bio-phantoms

Built by **Aiman Malib**

> One C constant can freeze a Baochip BIO core, and the official check passes it. I mapped every case from the RTL and patched the check.

[Code](https://github.com/aimanmalib/bio-phantoms) · [Video](https://youtu.be/3dqI3_gtPzY) · [Write-up](https://github.com/aimanmalib/bio-phantoms/blob/main/docs/WRITEUP.md)

**Tracks:** BIO I/O engine, Verification, Xous (Rust OS), Tooling  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing  
**Runs on:** Board and simulator

## The problem

Anyone who writes a BIO program can hit this with a normal constant, and the core stalls with no error message. Teams in this hackathon already ship BIO code to real boards. I scanned 27 distinct BIO programs from 23 other public entries: the official check reports 0 words, the patched check reports 8, all latent for now. The patched check catches these words right after linking, before they reach a board. The full list also helps whoever maintains bio-sim, and the author of the official check already names my pull request 9 in their pull request 10. I picked this because the RTL is published. On a closed chip I could not have checked any of it.

## What it does

The Baochip-1x has four BIO cores for real-time I/O. Their registers x16 to x31 are FIFOs, a quantum timer, GPIO and event lines, not storage. The docs list two errata: a register field that an instruction never reads can still pop a FIFO (BUG 1) or halt the core (BUG 2). The toolchain checks for those two. I wanted to know if that list is complete.

It is not, and plain C can hit it. `#define LED_PINS 0x00FF0000u` compiles to `lui x11,0xff0`. Bits 19 to 15 of that word are 30, the event register. Once the program sets an event mask, the core stops on that line and waits for an event it never asked for. The official post-link check says PASS. In simulation the LED pin never rises in 120,000 cycles.

How I checked: I wrote down, as code, which side effects each instruction may have. Then I ran 1,310,224 cases on the unmodified RTL in Verilator. Every mismatch matches one written rule; 0 are left over. A bounded SymbiYosys check, depth 25 from reset, finds no phantom access outside the map.

What works today: the official check misses 288,632 of the 303,347 words that hit a phantom register. With my patches to bio_errata_check.py and clang2rustasm.py it misses 0, and the same C file lights its pin at cycle 110. `make repro` replays 26 known cases in the pinned bio-sim image and all 26 match. The patches are filed upstream: bio-sim pull requests 9 and 11, xous-core pull request 1035, baochip-1x issue 28. A browser page runs the same check on pasted instruction words.

The method also found lost writes in the event register (4,440 of 22,100 cases) and in contested FIFO writes (1,184 of 2,272).

I have no board. The Bao ECU author ran my nine kit tests on their Dabao at both dividers; not my board. On 14 December, bare metal from their C SDK, they reported 16 of 18 readings matching the RTL, t3 (H2) stuck, no log. On 15 December, under Xous, they shared logs, in silicon/results/: 18 of 18 readings match the RTL across 2 runs, t3 included. BUG 1, BUG 2, H1 and H2 reproduce on silicon (BUG 2 and H1 at the even divider only). Other teams' board logs agree with the RTL wherever they can be judged: 2 BIO records match, 0 differ.

Next: the patched check merged.

## How it's made

All of the code in the repo is new. I started on 13 November, ten days into the hackathon.

New: the executable spec of the BIO register table, the sweep driver and classifier, the generated errata map, the formal properties, the C demo, the patches to bio-sim's check and rewriter with their tests, the browser checker, the event register and FIFO sweeps with their maps, Verilator harnesses for two engines of the crypto block (public-key, and the Keccak core of the hash engine), the tables that set other teams' board logs against the published RTL, the board replay kit, the Xous app, the scan of other entries, the upstream issue, and the pull requests to bio-sim and xous-core. The Xous app runs as a Xous process under the kernel in hosted mode (make xous-emu, 608 of 608 readings match); its BIO answers come from the RTL table, not the chip.

Brought in and used unchanged, at pinned commits: bio-sim and its Docker image, the RTL and the errata page from baochip-1x (fetched and checked by hash, not copied), xous-core, Verilator, SymbiYosys, and bio-loader's upload format.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
