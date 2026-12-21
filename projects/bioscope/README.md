# BIOScope

Built by **Harish Kotra**

> 4-ch BIO logic analyzer on Dabao: PicoRV32 capture, Xous stream, live EchoKit traces + trigger chirp.

[Code](https://github.com/harishkotra/BIOScope) · [Video](https://youtu.be/QLxtwWWYUPU) · [Write-up](https://x.com/HarishKotra/status/2129280004207096146)

**Tracks:** BIO I/O engine, Xous (Rust OS), Tooling  
**Chip features:** BIO cores, MMU / Xous  
**Runs on:** Board

## The problem

I wanted to explore what makes the Baochip-1x fundamentally different from conventional microcontrollers. Having already built SEALED and BaoKey around its security capabilities, I wanted to challenge myself to build something that leverages its programmable BIO I/O cores instead.

Debugging communication between hardware components is often frustrating because you cannot physically see what is happening on the wires. Developers typically rely on external logic analyzers, oscilloscopes and desktop software to understand these signals.

With BIOScope, I wanted to turn the Dabao board itself into a programmable logic analyzer and protocol debugger, using its BIO cores for precise signal capture and repurposing an EchoKit DIY board as a dedicated visual and audio interface. The idea is to make hardware debugging more accessible, portable and interactive while demonstrating a practical application of open silicon and programmable I/O.

Rather than simply building something that runs on Dabao, I wanted to build something that makes a compelling case for why Dabao exists.

## What it does

BIOScope is a 4-channel logic analyzer that uses Baochip BIO as the capture engine and an EchoKit DIY (ESP32-S3) as a live visual and audio front-end.

The problem is that debugging high-speed digital I/O on a new SoC usually means either a bulky external analyzer or a slow MCU GPIO ISR that smears the timebase. Dabao already has four PicoRV32 BIO cores clocked with the SoC (~700 MHz) and FIFOs that halt the producer when full. That is a better sample engine than bit-banging.

Approach: BIO Core0 generates an on-chip loopback stimulus (or you feed 3.3 V CMOS into PB1/PB2/PB3/PB11). Core0 wins GPIO writes by hardware priority. BIO Core1 samples those same pads once per quantum, packs four levels into a nibble, and pushes FIFO0. The VexRiscv host under Xous drains the FIFO and emits a documented B1OS frame stream over USB CDC (header, trigger, packed samples). A Python host draws ASCII traces and bridges frames to EchoKit over USB serial-JTAG. EchoKit firmware, not the stock voice-AI image, paints four rolling traces on the ST7789, flashes a red TRIGGER banner, and plays an 80 ms 1 kHz chirp on the MAX98357A.

Working today on real hardware: scope loopback 4000 needs no jumper wires. Header reports 4ch, mask 0x80E, ~10.7 kHz, bio_hz 700 MHz; ~25k samples with all 16 nibble values and ~50% duty on every channel. EchoKit shows four traces and one short beep per trigger. Serial UF2 flash, pin mux (IOX AF1), and a host bridge that retries USB-JTAG EAGAIN are all documented.

Next: UART/SPI/I2C decode on the same nibble stream, a real edge/pulse-width trigger, RLE frames so USB-JTAG keeps up, and PulseView/Sigrok export.

## How it's made

- Two BIO kernels in Rust (bio_code!) plus C twins for bio-sim: Core0 stim with x21 level writes, Core1 quantum sampler that never steals OE, first-sample trigger flag in FIFO bit 16.  
- Xous scope command (pins / rate / loopback / capture) that claims BIO cores + FIFO0, drains samples, and streams B1OS over USB CDC.  
- Wire format (magic 0xB105, ASCII B1OS hex lines) with matching parsers on Dabao, host Python, and EchoKit.  
- New EchoKit firmware: ST7789 4-ch traces, trigger banner, I2S chirp (MAX98357 on GPIO 15/16/7). Not the voice-AI stack.  
- Host viewer/bridge (host/scope.py) with DTR/RTS off and EAGAIN retries so ESP32-S3 USB-JTAG does not reset or stall Dabao.  
- Serial UF2 flasher, wiring docs, and a no-jumper loopback demo.

Brought in:

- bunnie's dabao-console out-of-tree Xous app as the crate skeleton (AES/CTAP/WS2812 commands still in-tree, unused by the demo).  
- Matching xous-core rev 4e9a9909 loader + kernel UF2s from CI.  
- EchoKit pinout from echokit_box (ST7789 + I2S), reimplemented as a scope UI.  
- Dabao v3c pinout for header mapping (PB1/2/3/11).

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
