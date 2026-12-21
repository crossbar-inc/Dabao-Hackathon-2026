# BaoSieve

Built by **Ajay B**

> A 4-core inline SPI flash security firewall on Baochip-1x's RV32E BIO coprocessor, verified in ASIC RTL and on physical Dabao A0 silicon.

[Code](https://github.com/AjayCSE29/BaoSieve) · [Video](https://youtu.be/m-a2xUGvqoI) · [Write-up](https://github.com/AjayCSE29/BaoSieve/blob/main/docs/THREAT_MODEL.md)

**Tracks:** BIO I/O engine, Verification, Countermeasures, Tooling, Other  
**Chip features:** BIO cores  
**Runs on:** Board and simulator

## The problem

External SPI NOR flash is one of the weakest links in embedded and server security—a single rogue Page Program (0x02), Sector Erase (0x20), or Chip Erase (0xC7) can brick a device or implant persistent rootkits, while unauthorized reads can exfiltrate secrets. Traditional MCUs can't safely filter SPI inline at deterministic cycle granularity without stalling the main CPU, and dedicated FPGA/CPLD interposers add hardware cost.

I built BaoSieve because Baochip-1x's BIO engine is uniquely suited to this problem: four deterministic RV32E cores coupled by hardware FIFOs and quantum dividers let you isolate parsing, policy enforcement, transmission, and invariant monitoring into separate silicon execution units.

Potential users include open-hardware engineers, BMC/server firmware security teams, embedded security researchers, and hardware-wallet or IoT builders who want verifiable, tamper-evident flash protection without an external FPGA. What excites me most is proving that general-purpose programmable I/O silicon can enforce hard, cycle-accurate security boundaries—and watching the same policy logic pass both full ASIC RTL waveform checks and live 350 MHz Dabao A0 hardware.

## What it does

Embedded systems routinely store bootloaders, firmware, and secrets on external SPI NOR flash. If the host CPU or a DMA engine is compromised, it can issue unauthorized reads, overwrite protected blocks, or wipe the chip. Software checks on the host cannot defend against a compromised host, and external FPGA firewalls add cost and complexity.

BaoSieve solves this by turning Baochip-1x's 4-core RV32E BIO coprocessor (bio_bdma) into a programmable, hardware-isolated inline SPI security firewall. All four cores and four hardware FIFOs form a strictly unidirectional pipeline, with every image fitting inside the 3,840 B per-core RAM limit:  
- Core 0 (baosieve_rx, 190 B): Polls upstream SPI Mode 0 (CS_IN_n, SCK_IN, MOSI_IN), detects framing and mid-byte CS aborts, and pushes decoded bytes to FIFO0.  
- Core 1 (baosieve_policy, 2,816 B): Enforces a write-once locked policy provisioned over FIFO2—opcode allowlists, stateful WREN (0x06) tracking, address-window permissions, and wraparound checks—while emitting cycle-stamped 2-word audit logs to FIFO3. It uses a hybrid forwarding path: 4-byte cut-through for 0x03 READ with live MISO return and per-byte NO_READ mid-stream boundary aborts, plus zero-leakage store-and-forward for writes and erases (0x02, 0x20, 0xC7).  
- Core 2 (baosieve_tx, 290 B): Drives downstream SPI via the hardware x20 quantum divider, relays MISO_HOST, and asserts TAMPER_LATCH on violations.  
- Core 3 (baosieve_monitor, 36 B): Independent invariant checker that raises INVARIANT_FAIL if Core 2 ever drives CS_OUT_n while TAMPER_LATCH is latched.

Working today: A single script (./scripts/setup_and_verify.sh) passes 16/16 Verilator ASIC RTL tests, 4/4 SCK_IN timing sweeps (128–256 cycle half-periods), and generates a 6-transaction BIO-surfer FST waveform. On physical Dabao A0 silicon at 350 MHz (stock signed Xous, no flashing), the same policy engine (1,504 B) runs over FIFO0 via bio-loader and passes 6/6 cases (9/9 hardware-timestamped audit records).

Next, I plan to build a Xous BIO server exposing all 4 cores and FIFOs for live physical SPI flash wiring and MMU-isolated policy provisioning.

## How it's made

BaoSieve was built entirely from scratch during the hackathon in a fresh repository. Everything new includes:  
- Four RV32E C BIO firmware images (baosieve_rx, baosieve_policy with hybrid cut-through READ/MISO and mid-stream boundary abort, baosieve_tx, baosieve_monitor) plus a fault-injection image (baosieve_tx_faulty) to prove Core 3 catches rogue TX behavior.  
- A physical Dabao A0 port of the policy engine (baosieve_policy_dabao, 1,504 B) and Python host runner (run_on_dabao.py) verified at 350 MHz over FIFO0 on stock signed Xous without dev-mode or flashing.  
- A 16-test Verilator ASIC RTL suite, 4-point clock timing sweep, 6-transaction BIO-surfer FST showcase generator, and one-command reproducible verification script.  
- A zero-dependency C99 audit log decoder (tools/baosieve_audit_decode.c), threat model documentation, and two minimal upstream bio-sim patches (Zig 0.13 objcopy/linker fix and optional GPIO pad-readback loopback).

Upstream tools used as-is (not written by me): baochip/bio-sim (pinned commit) and baochip/bio-loader.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
