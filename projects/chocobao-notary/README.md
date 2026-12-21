# ChocoBao Notary

Built by **Shreyas Mhatre**

> A tiny pocket computer and game console on the Dabao, plus a witness: an I/O core timestamps events, an isolated process signs them.

[Code](https://github.com/The-Shreyas-M/chocobao) · [Video](https://youtu.be/P5a4DR0Rv2Q) · [Write-up](https://github.com/The-Shreyas-M/chocobao/blob/main/docs/STORY.md)

**Tracks:** BIO I/O engine, Xous (Rust OS)  
**Chip features:** BIO cores, MMU / Xous, Crypto / Signing  
**Runs on:** Board

## The problem

Sensor logs are easy to fake: anyone who controls the PC or cloud can edit a number and nobody can tell. That matters for things like a vaccine cold-chain temperature log or a shock sensor on a shipped crate. The Notary timestamps an event with a BIO I/O core and signs it on the chip, so later edits are detectable offline. It can't prove the sensor told the truth, only when the value arrived and that it wasn't changed afterwards.

I also wanted it to be a fun thing: a multi-tool you carry around and quickly pull out to create super secure passwords, passphrases and PINs with the chip's hardware random number generator and type them into a PC or a phone over USB-C, or to get a random number, roll dice and much more, including 21 games like Doom, Jetpack Joyride, Tetris and Pac-Man. I absolutely needed it to be the most fun thing I could build, while still being really useful at its core job, the Notary. That's why it's called ChocoBao: it's disguised as a fun little device, but it actually does something important, and it takes full advantage of the chip's hardware.

## What it does

ChocoBao is a tiny pocket computer and game console built on the Baochip Dabao: a 128x64 OLED, six buttons and a buzzer, no PC needed. The arcade has 21 games, led by a raycast 3D Doom with 5 levels, plus Jetpack Joyride, Road Rush, Subway Run, Ninja Run, Star Drifter (3D space), Tetris, Pac-Man, Space Invaders, Solitaire, Minesweeper and more, all with their own tunes on the buzzer. Around the games it plays music through a BIO core, has tools (a password maker that types into a PC, calculator, dice, Mandelbrot zoom and more) and keeps its settings and high scores in ReRAM. Its real party trick is the Notary, a pocket witness. The problem: sensor logs are easy to fake once the PC or cloud in between is compromised, and a plain log file proves nothing. An ESP32 sensor node sends a reading over one wire. A BIO I/O core timestamps the pulses with its own clock, so the screen, USB and music cannot smear the time. The reading is signed with Ed25519 by a key that lives in its own Xous process (chocosigner), created from the hardware TRNG on every power-up. The app can only ask for signatures; no message returns the key. Hold OK and the Dabao types the proof into any PC as a USB keyboard, and a short Python script (tools/verify.py) checks it offline and says VALID or INVALID. MMU demo (Lab > MMU demo): a second, untrusted process is told exactly where the key page is and tries to read it. The kernel kills only that process; the app and the signer carry on and the key still signs. Honest limits: the sensor itself can still lie (the Notary proves when a value arrived and that nobody changed it, not that it is true), the board is in developer mode, and the key is new on every power-up.

## How it's made

Everything in the repo was built for this hackathon: the ChocoBao app (21 games, music, tools, settings), the Notary with BIO pulse capture, the separate signer and sandbox Xous processes and the MMU demo, tools/verify.py, the ESP32 sensor node script, the docs, and a small patch to xous-core (1 MHz OLED I2C and build changes). Not mine: Xous, the Baochip bootloader and HAL libraries, and the Dabao board design. Built with help from Claude Code as a coding assistant.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
