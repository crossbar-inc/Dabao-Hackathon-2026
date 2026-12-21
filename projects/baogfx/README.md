# baogfx

Built by **Sagar Rana**

> Display driver + graphics library for the Baochip-1x

[Code](https://github.com/SoarinSkySagar/baogfx/) · [Video](https://youtu.be/-zdXZQ41P1w) · [Write-up](https://github.com/SoarinSkySagar/baogfx#readme)

**Tracks:** Xous (Rust OS), Tooling  
**Chip features:** MMU / Xous, Other  
**Runs on:** Board

## The problem

I needed a fast screen on a Dabao for a game port. The first version bit-banged the display from the CPU, pushing every pixel out over GPIO. It was unusable: the screen visibly painted from the top down, the picture was inconsistent, and the frame rate was very low.

Fix attempt 1, hardware SPI with the uDMA, following xous-core's driver: the screen went blank. With no UART adapter, I built a self-test firmware that tried five variations (DMA backpressure on/off, 8/16-bit words, commands over SPI) and printed register values on the screen. All five drew colour bars, so the DMA itself worked. That exposed the first real bug: one SPI command's length field holds at most 65,536 words, and a frame is 67,200, so the overflow corrupted the word size. Chunking fixed it.

Fix attempt 2: the game was still blank. On-screen checkpoint lines showed the panel dying right after the first frame's set-window commands, which were going through the SPI master. Sending commands over GPIO and only pixels by DMA fixed it (xous-core's SH1107 driver hints that the uDMA reports done before the last byte leaves the wire; that's my likely explanation, not proven). Overlapping sends with rendering and doubling the clock then took it from 11 to 21 fps.

After all that I decided to package it as a driver, so nobody else building a Baochip project with a screen has to go through it. Anyone making a wallet UI, a game or a dashboard on a Dabao could use it, and supporting a new display chip is one more driver file.  
It started bare-metal, and I then added a Xous backend so apps running under the OS can draw through the same driver instead of each re-solving this.

## What it does

The problem: the Baochip-1x has no display stack. Putting pixels on an SPI screen means working out the uDMA SPI master's registers and command format, which memory the DMA can read, and what the panel does when you get it wrong. Bit-banging the display from the CPU is the easy route, but it paints the screen visibly from the top down at a very low frame rate, and getting the DMA path working took us days of blank screens.

What baogfx is: a display driver and graphics library for the Baochip-1x, in C with Rust bindings. It runs bare-metal, and a Xous display service lets Xous apps use it too. You describe the display in a config (panel, pins, rotation, SPI clock, refresh rate, fps cap, backlight dimming), create an instance from it, and draw on its canvas: lines, shapes, scaled text, image blits. Present sends the frame to the glass.

How it works: each frame lives in IFRAM, the only memory the uDMA can read, and is streamed by SPIM2 + uDMA in chunks while the CPU renders the next frame. Panel commands go out over GPIO; only pixel data uses the SPI master. Buses (SPI with DMA, bit-banged I2C) and controller drivers (ST7789, ST7735, ILI9341, ILI9488 over 18-bit, SSD1306, SH1106, SH1107 mono OLEDs) are plug-ins; apps always draw RGB565 and the driver converts. Hardware access is isolated in a small layer, so there are two backends: bare-metal (direct register access, tested on the board) and Xous (pins and clock via the HAL service, SPI via bao1x-hal), where a display service owns the instance and other apps draw through messages. The canvas, display and controller layers are identical in both.

## How it's made

baogfx, all of it new:

- The C core: four layers (bus, controller driver, display instance, canvas), 15 panel presets across 7 controllers, SPI + uDMA streaming from IFRAM with chunking and timeouts, a bit-banged I2C bus, 18-bit and 1-bit output conversion, and a text console. Doom runs on it on a real Dabao with an ST7789 at 21 fps.  
- A Xous display service (xous/, crate baogfx-xous): one service owns the panel, and other apps draw into their own frame with a small client library and send it over. Only the hardware layer is new (pins and the SPI master through bao1x-hal and the HAL service); the canvas, display and controller layers are the same code as bare-metal.  
- Rust bindings: a no_std, allocation-free crate with raw FFI plus safe wrappers (Config builder, Display, Canvas). Its build script compiles the C library for the board, for Xous or for a PC, and it has host tests.  
- 127 host unit tests of the C code and glue (drawing, every controller driver, the Xous glue), checking the exact bytes sent to each controller, plus Rust tests for the bindings and the Xous service.  
- Documentation: a README, a usage guide, and a font generator.

Brought in: baochip-sdk (samblenny) supplies the millisecond timer for the bare-metal build through one small port file. The Xous crate uses xous-core's bao1x-hal, xous and xous-names. Register layouts and the SH1107 init sequence were read from xous-core.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
