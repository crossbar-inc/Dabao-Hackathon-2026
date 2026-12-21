# ChaosBox

Built by **Harish K**

> An interactive museum-grade playground on a Meta Portal powered by live physical randomness from Dabao’s TRNG.

[Code](https://github.com/harishkotra/chaosbox) · [Video](https://dev.to/harishkotra/building-chaosbox-turning-a-hardware-trng-into-a-museum-grade-touchscreen-installation-1n7i) · [Write-up](https://dev.to/harishkotra/building-chaosbox-turning-a-hardware-trng-into-a-museum-grade-touchscreen-installation-1n7i)

**Tracks:** Xous (Rust OS), Other  
**Chip features:** MMU / Xous, Other  
**Runs on:** Board

## The problem

Most people never get to feel or see what a hardware TRNG actually does. Developers test randomness with statistical suites, while everyday users have no intuition for physical entropy.

ChaosBox bridges that gap by making physical silicon randomness immediate, playful, and visually memorable, something anyone walking past a touchscreen wants to touch. It’s exciting for hardware hackers, educators, museum/conference demos, and anyone curious about how physical silicon noise can seed art, games, and digital life.

## What it does

Hardware true random number generators (TRNGs) are usually invisible, buried inside security chips or reduced to dry hex dumps. ChaosBox turns Dabao’s Baochip-1x hardware TRNG into a tactile, interactive digital installation on a 10-inch Meta Portal touchscreen.

A lightweight, zero-dependency Python bridge on the host Mac connects to Dabao over USB CDC (/dev/cu.usbmodem*) running Xous, harvests live hardware TRNG words via trng pump, and streams them over HTTP and WebSockets (adb reverse) to a fullscreen, landscape Android WebView APK on the Portal. When Dabao is unplugged, the UI transitions to a "Waiting for silicon" state and disables fresh-entropy actions never silently falling back to software PRNG and automatically recovers on reconnection.

ChaosBox features four experiences unified by Entropy DNA (a deterministic xoshiro128** engine seeded by 256-bit hardware TRNG seeds):

1. Entropy (Create): Curl-noise flow fields, spiral galaxies, and mathematical blooms with curated palettes (Aurora, Molten Gold, Ocean, Nebula, Sakura) and touch-driven vortices.  
2. Silicon Life (Evolve): Hatch, pet, collect, and breed procedural creatures across 6 archetypes in a miniature ecosystem, with local persistence.  
3. TrueDice (Play): Dimensional 3D-projected D6/D20 dice, metallic coin flip, and decision wheel using unbiased rejection sampling from hardware bytes.  
4. Entropy Lab (Explore): A live central byte-distribution reactor connected to a bitstream waterfall, 16×16 binary mosaic, and throughput telemetry.

Any artwork’s 256-bit DNA can be hatched into a creature, and any creature’s DNA can be transformed back into generative art. Next, we’d add Dabao capacitive touch input and multi-device networked entropy sharing.

## How it's made

Everything in the ChaosBox repository was built during the hackathon:

- Mac Hardware Bridge (bridge/server.py): Python 3 stdlib HTTP + WebSocket server for USB serial TRNG harvesting, disconnect/reconnect recovery, and live streaming.  
- Portal Web App (web/): Custom Canvas 2D / 3D-projection rendering engines, Web Audio API procedural sound effects, localStorage persistence, and the 256-bit Entropy DNA system.  
- Android Portal APK (android/, scripts/build_apk.sh): Fullscreen, landscape, keep-screen-on WebView wrapper built with Android SDK CLI tools.  
- Existing: Uses the stock Xous firmware (v0.10.2-229-g96ea02190) already on the Dabao for trng pump and ver xous.

---

Written by the builders for their hackathon submission. For build instructions, issues and the latest version, see the project's own repository. [Back to all projects](../../README.md)
