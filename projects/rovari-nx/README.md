# Rovari NX

**3rd place**, Dabao Hackathon 2026

Built by **Armstrong Subero**

> Plug a VGA monitor, keyboard, mouse and USB flash drive into a Dabao and it boots a Unix like desktop OS that plays Doom.

[Code](https://github.com/ArmstrongSubero/rovari-nx) · [Video](https://www.youtube.com/watch?v=y2-sEDl0w3k) · [Write-up](https://github.com/ArmstrongSubero/rovari-nx/blob/main/docs/Rovari_NX.pdf)

**Tracks:** BIO I/O engine, Other  
**Chip features:** BIO cores, Other  
**Runs on:** Board

## The problem

I wanted to see how far one Dabao could be pushed toward being a full computer, and the BIO is what made it possible. Most microcontrollers that drive a screen or a USB keyboard do it with dedicated hardware. The Baochip has neither, but the BIO cores are flexible enough to become a video card and a USB host at the same time, on the same chip, while the CPU runs an operating system.

The problem it solves is giving people a computer they can understand all the way down. Every layer here is open, the chip, BIO programs, drivers, OS and the apps. A student can write a Lua app on the board itself, read the driver that talks to their keyboard, or open the BIO program that makes the VGA signal. I teach embedded systems and write books on it, and this is the kind of machine I want people to be able to learn on.

What excites me is that the BIO turned out to be enough to run a display and three USB ports at once, low and full speed mixed, with NuttX's stock drivers running unchanged on top. I was really excited about the caapbilties of the Baochip after that. Seeing Doom come up on a monitor from a Dabao, with a USB keyboard and mouse, was proof that this chip can be a whole computer! hosting 3 usb devices on a device without USB host interface is very exciting!

## What it does

Rovari NX turns a single Dabao into a small computer you can sit in front of and use. You plug in a VGA monitor, USB keyboard, USB mouse and a USB flash drive, power it up, and it boots into a desktop with a terminal, a file browser, Lua apps and games.

The Baochip dosen't have a display controller or USB host controller, so both are made out of the BIO. Three BIO cores scan out a 640 by 480 VGA picture at 60 Hz from a frame in SRAM. Core 0 makes the syncs, core 1 puts out the pixels and core 2 feeds each line by BIO DMA, so the CPU only writes bytes into memory.

The fourth core runs one program that is a USB host for three sockets at once, with low and full speed devices mixed. It handles every bit, the keep alives and the bus resets itself.

On top of that sits my NuttX port for the Baochip. I wrote a NuttX host controller driver that makes each socket a root hub port, so NuttX's own keyboard, mouse and mass storage drivers run unchanged. The keyboard appears as /dev/kbda, the mouse as /dev/mouse0 and the drive as /dev/sda with a FAT file system on it.

The desktop boots with an animation, credits the Baochip, and gives a launcher you drive with the mouse or the keyboard. The terminal opens the NuttX shell in a window, and there is a Lua prompt and a file browser. Apps are written in Lua with a screen module. You write one on a PC, put it on the flash drive and right click it to copy it onto the board, where it stays.

Doom is ported from RP2040 Doom. Its compressed data is too big for the program slot, so the desktop copies it once from the flash drive into RRAM, and Doom then reads it in place at every boot. This project also makes use of the large memory on Baochip.

## How it's made

The NuttX port for the Baochip and everything on top of it. That includes the three socket USB host program for the BIO and its driver, the NuttX USB host controller driver, the VGA console and drawing API in the port, and RRAM driver port. It also includes the Rovari NX desktop with its terminal window, file browser, Lua screen module, built in apps and app storage in RRAM, and the port of RP2040 Doom to NuttX with its installer.

I also found and patched two bugs in NuttX's own keyboard and mouse drivers along the way.

The project stands on code I brought in. The Dabao C SDK, whose VGA example the display uses, is mine, as is the Baochip emulator I used to test and fuzz the USB stack. NuttX, Lua and RP2040 Doom are third party.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
