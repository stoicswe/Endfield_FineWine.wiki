# Performance on 16 GB Macs

## Overview

This page provides detailed performance analysis and optimization guidance for running **Arknights: Endfield** on Apple Silicon Macs with **16 GB of unified memory**. The information is based on empirical measurements and community testing, offering practical guidance for getting the best possible experience on memory-constrained machines.

> **Note:** This documentation complements the broader [installation guide](installation.md), [graphics-performance guide](graphics-performance.md), and [troubleshooting guide](troubleshooting.md). For general CrossOver setup and anti-cheat configuration, refer to those documents first.

## TL;DR Summary

- **Endfield runs on 16 GB Macs** at mostly Low settings, but **memory is the limiting factor**, not GPU performance
- **Quit all background applications** before launching (browsers, chat apps, Creative Cloud, AI assistants)
- The **Unity main thread** runs at ~100% under Rosetta 2 — this is the primary performance bottleneck
- **Texture Quality** is the main memory lever — use Low or Medium on 16 GB
- **DLSS/DLAA works** through MetalFX on the DXMT backend; TAAU or FSR3 are safer alternatives on stock DXMT 0.80
- Expect **~45–60 FPS** on Medium/Low settings; **~120 FPS** is achievable on M4 Pro/Max with 24 GB+

## Hardware & Software Context

| Component | Requirements/Notes |
|-----------|-------------------|
| **Mac** | Apple Silicon (M-series); Intel not supported |
| **macOS** | 15 (Sequoia) or newer recommended; tested on 27.0 / 26.5 |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`) |
| **CrossOver** | 26.3 specifically (patched Wine 11.0 ABI) |
| **Memory** | 16 GB unified memory — game's 5–6 GB GPU allocations share pool with OS and other apps |
| **Graphics Backend** | DXMT (`-force-d3d11`) recommended; D3DMetal fallback available |

## Performance Measurements

### Test Configuration

- **Machine:** Apple M4 Pro (10-core CPU) or M4 (base), 16 GB unified memory
- **macOS:** 27.0 (or 26.5)
- **CrossOver:** 26.2.0 with patched modules
- **Game Version:** Endfield 1.5.3
- **Renderer:** DirectX 11 mode (`-force-d3d11`)

### Session Comparisons

| Metric | Session 1: D3DMetal 3.0, other apps open | Session 2: GPTK 4.0b2, browsers/chat closed |
|--------|------------------------------------------|--------------------------------------------|
| Endfield.exe memory (`top` MEM) | 8.9 GB | 7.7 GB → 11 GB as areas loaded |
| GPU memory in use (AGX) | 5.4 GB | 5.3 → 6.2 GB |
| GPU busy (AGX "Device Utilization %") | 56% | 54–66% |
| Swap used | 6.8 GB of 8 GB (1.1 M swap-outs) | 2.4 GB at launch → 4.9 GB |
| Free memory (`memory_pressure`) | ~23% reported, ~80 MB truly free | 70% at launch → 20–30% in play |
| Busiest game threads (`ps -M`) | one at ~100% | ~100%, 27–36%, 20–26% |
| `kernel_task` CPU | 47% | not measured |
| Outcome | **stutter; froze** after teleporting into large area | **"seriously very playable", no freeze** |

### Key Observations

1. **Memory pressure is the primary constraint** — 16 GB Macs experience significant swap pressure during sustained play
2. **GPU utilization is moderate** (50–66%) — the bottleneck is the Rosetta 2-translated Unity main thread, not