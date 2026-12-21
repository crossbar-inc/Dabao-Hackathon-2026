# biorun

Built by **Armstrong Subero**

> A C and Python for the BIO core with one call. No BIO assembly or other tools needed.

[Code](https://github.com/ArmstrongSubero/dabao-biorun) · [Video](https://youtu.be/gAE9_nkLcaM) · [Write-up](https://github.com/ArmstrongSubero/biorun/blob/main/writeup/biorun_Writeup.pdf)

**Tracks:** BIO I/O engine, Tooling  
**Chip features:** BIO cores  
**Runs on:** Board

## The problem

I wrote the bare metal C SDK for the Dabao, and the question I kept getting was how to use the BIO without learning its assembly. The cores are the best part of the chip and almost nobody can reach them.

biorun is for anyone who writes C or Python. A student with CircuitPython can put a WS2812 driver or a quadrature decoder on a BIO core from code.py. A firmware engineer can write a custom protocol in C and have it running in minutes, where before it was an evening of assembly and hand checked machine words.

What excites me is that it is a base. The C path dosen't have any OS under it, so the same tool can carry the BIO into FreeRTOS, Zephyr, NuttX and MicroPython, where it could not be used before. More people using the BIO means more drivers written for it, and that makes the chip worth more to everyone who owns one.

## What it does

The BIO is four RISC-V cores at 700 MHz with exact pin timing. To use them today you write BIO assembly by hand, turn it into machine words, paste the words into your program and load them yourself. Thats exhausting!

A UART transmitter done that way is 23 lines of assembly, 20 machine words and a block of setup calls. Most Dabao owners will never get that far.

biorun gives two easier ways in.

C path. You write a normal C function in main.c and start it with bio_run or bio_run_every. The bioc tool on the PC finds those functions, builds them for the BIO core with the standard RISC-V GCC, rewrites the instructions the core would misread, and generates the headers. So a UART transmitter that required tedious hand written assembly becomes one short C function and one call. It runs on my bare metal Dabao SDK, without Xous, Rust or Zig being needed.

Python path. biorun is built into my CircuitPython port for the Dabao. You write a Python function in code.py and call biorun.run_every. A small compiler frozen into the firmware turns that function into BIO machine code on the board and starts it on a core. Save the file and it runs, with nothing to install on the PC. It is the Viper idea from MicroPython, aimed at the BIO cores.

Next: bring the C path to FreeRTOS, Zephyr, NuttX and MicroPython, since bioc does not depend on any OS, and grow the part of Python the board compiler accepts.

## How it's made

Brought in: my bare metal Dabao SDK with its BIO driver, and my CircuitPython port for the Dabao.

New for the hackathon: the bioc tool and its headers, the biorun module and the on board compiler behind it, the baobio C module that gives CircuitPython access to the cores and their memory, all the C and Python examples, the reference sheets for using it, the docs and the write up.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
