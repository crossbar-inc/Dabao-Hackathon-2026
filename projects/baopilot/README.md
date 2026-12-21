# BaoPilot

Built by **Arpit Kumar**

> AI agents write Baochip BIO drivers; the chip's own open RTL checks every pulse and tells the agent what to fix.

[Code](https://github.com/Pseud0n1nja/baopilot) · [Video](https://youtu.be/SrSefrWS6Sk)

**Tracks:** BIO I/O engine, Verification, Countermeasures, Tooling  
**Chip features:** BIO cores  
**Runs on:** Simulator

## The problem

I did not have a Dabao board, so I needed a way to know whether BIO code was right without one. Many people who want to try this chip are in the same position, and so is any AI agent: it can write a driver in seconds but cannot see a pin.

Baochip makes a better answer possible because its RTL is public. The agent can be checked against the design the chip was made from, which a closed chip does not allow.

It is for firmware developers using AI tools, people learning BIO without hardware, and teams that want a repeatable timing test in CI. One example of why this matters: Baochip's WS2812 example produces a 200 ns first pulse on later LEDs when output snapping is off, below the 250 ns datasheet minimum. The code looks correct when you read it. BaoPilot reported it on the first run.

## What it does

AI now writes a lot of firmware, but I/O timing bugs compile cleanly and look fine in review. Finding one normally takes a board and a logic analyzer. On a closed chip, a simulator is only someone's model of the part, so a passing test can be one guess agreeing with another.

BaoPilot is an MCP server and command-line tool that lets a coding agent check its work against the real Baochip design. The agent writes a C program for a BIO core and a timing contract that says what the pins must do. BaoPilot compiles the program with Baochip's own toolchain, runs it on the unmodified BIO RTL using bio-sim, and measures every pin edge. It checks pulse widths, decoded data, CRCs and response times. If something is wrong, the agent gets the exact bit, clock cycle, measured time and allowed range, then fixes the code and tries again. It can also search the RTL when the documentation is unclear.

Working today, in the simulator:  
- Tripwire, a tamper loop that sends pseudo-random bits down a wire and checks each echo within 71 ns. A cut or short raises the alarm in 0.54 µs and a reroute in 0.76 µs, with no false alarm on an intact wire.  
- A DShot600 motor-controller driver that computes its CRC on the BIO core.  
- Tests that inject 8 bugs into working drivers. All 8 are caught.  
- A small eval with two Claude models on six driver tasks: 18 of 24 first attempts passed, and 24 of 24 passed after RTL feedback.

I have not run it on a physical board. Next I would do that and compare real pin captures with the RTL, add multi-wire protocols such as I2C, and extend the same loop to the full chip with vex-sim.

## How it's made

Everything in the repo is new for this hackathon, apart from the items listed at the end: the MCP server and command-line tool, the timing-contract checker, the closed-loop wire model that can be cut, shorted or rerouted during a simulation, the Tripwire and DShot600 drivers, the bug-injection tests, and the eval with every attempt logged.

What I brought in: Baochip's open-source bio-sim (simulator, BIO RTL, C headers and assembly converter), which the setup script downloads at a fixed version, plus Verilator, Zig and the MCP Python SDK. The WS2812 example in drivers/ws2812_ref is Baochip's code, unchanged. I use it to validate the checker.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
