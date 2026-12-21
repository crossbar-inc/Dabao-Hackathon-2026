# BaoScope

Built by **Vihaan Patel**

> 8-ch logic analyzer + on-chip UART/I²C/SPI decoder built from the Dabao's BIO cores: 17.5 MS/s, CPU asleep, fully self-testing.

[Code](https://github.com/v1h44n17/baoscope) · [Video](https://www.youtube.com/watch?v=88yj7p8dNso) · [Write-up](https://github.com/v1h44n17/baoscope/blob/main/SUBMISSION.md)

**Tracks:** BIO I/O engine, Tooling  
**Chip features:** BIO cores, MMU / Xous, Other  
**Runs on:** Board

## The problem

Commercial-style logic analyzers typically require a dedicated FPGA or MCU. We built BaoScope to turn the Dabao into an 8-channel logic analyzer and protocol sniffer using only the chip's four BIO cores, allowing one open chip to handle capture and DMA writes while the main CPU sleeps.

## What it does

BaoScope turns the Dabao into a logic analyzer and protocol sniffer using only the chip's four BIO cores. Commercial-style analyzers need a dedicated FPGA or MCU; the Baochip's BIO lets one open chip do it while the main CPU sleeps.

How it works: BIO core 0 halts on its quantum clock and reads all GPIO at once, so sampling is cycle-exact (measured exactly 700 MHz / rate cycles per sample). It packs samples (1, 2 or 8 per word) and pushes them through an 8-deep FIFO to core 1, which DMA-writes them into RAM by walking a table of physical page addresses stored in its own instruction memory. Splitting sampling from the blocking store raised the clean rate from 5 to 17.5 MS/s. Core 2 generates test signals on the same pins, so every mode verifies itself with no wiring.

Working today: 8-channel capture at 17.5 MS/s (4 channels at 25 MS/s), 131,072 samples per run, exported as VCD for PulseView. On-chip decoders for UART (115.2k-2 Mbaud), I²C (100 kHz-2 MHz, START/STOP/ACK) and SPI mode 0 (up to 2 MHz, MOSI+MISO) stream decoded bytes to RAM through the same pipeline. One command (tools/demo.py) runs every test: 7/7 PASS on the board. Along the way I found and filed four upstream bugs (xous-core #1017-#1020), including USB CDC repeating whole 512-byte packets.

Next: faster decoders (record raw edges per frame for >2 MHz), a tighter DMA window, a sigrok/PulseView driver, and testing against external devices.

## How it's made

Everything in BaoScope is new: the baoscope Xous app (apps-dabao/baoscope: 16 BIO assembly programs for capture, DMA writing, UART/I²C/SPI decoding and self-test sources, plus the USB record protocol) and all host tools (capture.py, decode.py, demo.py, make_video.py). It builds on upstream xous-core (Xous, bao1x HAL, BIO API) at commit 99bbfcc1, which I did not write. Developed with AI coding assistance (Claude Code).

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
