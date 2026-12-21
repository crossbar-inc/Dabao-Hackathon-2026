# Doomchip

Built by **Sagar Rana**

> Running doom on thee Baochip-1x

[Code](https://github.com/SoarinSkySagar/doomchip) · [Video](https://youtu.be/07I2N5J-NW4) · [Write-up](https://youtu.be/07I2N5J-NW4)

**Tracks:** Other  
**Chip features:** Other  
**Runs on:** Board

## The problem

Doom is the standard "does it run on this" test for new hardware, and this was the first idea I had on getting the chip. It also works as a proof that the chip can drive a real display and run a nontrivial C codebase bare-metal on 2 MiB. The useful part for others is the debugging record and the reusable pieces: a working SPI DMA display path (including the 16-bit length-field and command-ordering pitfalls), a flash script that copes with the bootloader's USB resets, and a worked example of fitting a large program into the RRAM and SRAM budget. Anyone with a Dabao and an ST7789 can build it from the README

## What it does

Doom running bare-metal on the Baochip-1x (Dabao) with no OS, drawing to a 240x280 ST7789 over SPI at about 21 fps. The problem: Doom wants more RAM and storage than this chip has, and the board has no display or inputs. The shareware WAD is 4.2 MB against a 2 MiB app region, and Doom normally wants several MB of RAM.

Approach: I used the doomgeneric engine behind a small platform layer. A script cuts the WAD to 1.6 MB (no audio, E1M1 only, unused textures, flats and sprites removed by following Doom's state tables). The WAD is embedded in the firmware and read in place from RRAM, so lumps cost no RAM. Doom's heap is a fixed 1,400 KiB zone. The 320x200 frame is cropped and stretched exactly 1.2x to fit the panel with correct proportions. Frames are converted to RGB565 in IFRAM, the only memory the uDMA can read, and streamed by the SPI master's DMA while Doom renders the next frame. Panel commands go over GPIO and only pixel data over DMA, which was the fix for a blank-screen bug I debugged using on-screen checkpoints and a self-test build.

Working today (checked on the board): Doom running E1M1, 21 fps at 25 MHz SPI (11 fps at 12.5 MHz), on-screen boot log, flashing script. Not done: buttons C and D, the full four-button control scheme and the menu are only tested in an emulator and unit tests, since only two buttons are wired. Next: wire the other two buttons and play it properly, add more maps, and use a TE pin to remove tearing.

## How it's made

New: everything specific to the Baochip, which means the bare-metal firmware, the SPI DMA display driver, the RRAM zero-copy WAD reader, the WAD trimming tool, the button input scheme, the flash script with USB-reset retry, an X11 emulator, and host tests (25 for input). I also split the display code into a reusable library, baogfx, which Doom now uses.

Brought in: the doomgeneric Doom engine (five small patches of mine), samblenny's baochip-sdk (startup, timers, signing), register layouts read from xous-core, and id Software's shareware WAD, which isn't redistributed in the repo.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
