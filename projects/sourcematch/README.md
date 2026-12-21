# SourceMatch

Built by **Surya** (Team Surya)

> Reads every register of a real Baochip-1x and colours a live map of where the silicon matches its own published RTL.

[Code](https://github.com/SuryaXyz-art/SourceMatch) · [Video](https://youtu.be/0nF_4qqVlRg) · [Write-up](https://github.com/SuryaXyz-art/SourceMatch/blob/main/docs/findings.md)

**Tracks:** Verification, Tooling  
**Chip features:** BIO cores, Crypto / Signing, Other  
**Runs on:** Board

## The problem

All of SourceMatch was written during the hackathon:  
- the SVD + RTL blueprint builder, including the RTL parser for the apb_cr/sr/fr/ar register primitives and write-only detection;  
- the safety policy;  
- the serial scanner and the simulated chip used for testing;  
- the live web map;  
- the report generator;  
- the unit tests;  
- the findings in docs/findings.md.

Brought in, unmodified:  
- the official xous-core baremetal firmware, the CI build of commit 19bdc46. I flashed it as-is and use its peek command;  
- the published SVD (xous-core) and RTL (baochip-1x), fetched at pinned commits as input data.

## What it does

The Baochip-1x is an open chip: its RTL and register description (SVD) are public. But nothing tells you whether the chip in your hand matches those files. The SVD can't: the RTL gives 44 registers a non-zero reset value, and the SVD lists all 44 as zero.

SourceMatch builds a blueprint of 1,056 registers. It takes addresses and fields from the SVD, then follows the RTL link in each SVD entry to the apb_cr / apb_sr / apb_fr / apb_ar instance that defines it. From there it reads the true width, the true reset value, which registers are action triggers, and which can't be read back. Sources are pinned to exact commits.

It then reads every register of a real Dabao over USB, using peek in the official xous-core baremetal firmware. It colours a live map in the browser:  
- green: matches the RTL;  
- amber: differs for a cited reason;  
- blue: can't be checked by reading;  
- grey: skipped because reading has side effects;  
- red: a question for a human.

Click any square to see expected vs read, the differing bits, and the exact RTL line. It is read-only by default. Write tests exist, but they are gated behind a reviewed allow-list. Action, key, clock, power and reset registers are never written.

What works today, on a real board: a full scan takes 58 seconds with no hangs, and repeated scans give identical results. The first scan flagged 16 red registers. I traced each to a line of source:  
- 3 values set by boot firmware (hash engine left in SHA-512 mode, SRAM trim);  
- 11 registers with bits the SVD leaves out (uDMA data-size and pending bits, an 18-bit address documented as 12);  
- 1 write-only register (my tool's mistake, now detected automatically);  
- 1 surprise: the SD-card controller is commented out of the top-level RTL, but the SVD still documents its 112 registers.

Final result: 795 checkable registers, 741 match, 54 differ for a known reason, 0 open questions. I also found that 10 BIO DMA filter registers are write-only, so firmware can't read back the bounds it set.

Next: trace the last 40 amber registers to exact firmware lines, add probes for memory sizes and BIO FIFO depth, and compare many boards.

## How it's made

The whole software-visible register map: 1,056 registers across the CPU and interrupt CSRs, crypto engines (hash, AES, PKE, TRNG), BIO/BDMA, security mesh and glitch sensors, RRAM controller, always-on domain, SRAM trim, and the uDMA peripherals (UART, SPI, I2C, ADC). It reads them through the USB console of the official baremetal firmware. BIO (76 of 84 registers) and crypto (114 of 115) are verified at the register level; no BIO programs are run. The skipped ones are FIFO and TRNG data registers, where a read would consume data.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
