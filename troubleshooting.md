# Troubleshooting — Endfield_FineWine

Common failures when running **Arknights: Endfield** through the patched CrossOver build, and what to do about them. This is the single reference for diagnosing problems across the whole stack: build → deploy → anti-cheat → graphics → performance → modding.

> **Scope:** This document covers the patched CrossOver build (`CrossOver_Endfield_Patch.app`), the `Arknights Endfield` bottle, and the optional XXMI/EFMI mod stack. For deeper engineering detail, follow the links into the research docs. To capture logs for a bug report, see [Debugging & Log Analysis](#9-debugging-procedures--log-analysis).

---

## Table of Contents

1. [How to Use This Document](#1-how-to-use-this-document)
2. [System Requirements & Pre-Flight Checks](#2-system-requirements--pre-flight-checks)
3. [Quick Triage (Decision Tree)](#3-quick-triage-decision-tree)
4. [Setup & Deployment Issues](#4-setup--deployment-issues)
5. [Anti-Cheat & Launch Failures](#5-anti-cheat--launch-failures)
6. [In-Game Graphics Issues](#6-in-game-graphics-issues)
7. [Performance & Runtime Issues](#7-performance--runtime-issues)
8. [Configuration & Environment Issues](#8-configuration--environment-issues)
9. [Modding & Integration (XXMI / EFMI)](#9-modding--integration-xxmi--efmi)
10. [Debugging Procedures & Log Analysis](#10-debugging-procedures--log-analysis)
11. [Diagnostic Tools & Command Reference](#11-diagnostic-tools--command-reference)
12. [Escalation & Support](#12-escalation--support)

---

## 1. How to Use This Document

### Reading the structure

Every entry follows the same **Problem → Cause → Fix → Verify** shape:

- **Problem** — the exact symptom or error text you see.
- **Cause** — why it happens (short, so you can recognise it in a new context).
- **Fix** — the concrete steps, with copy-pasteable commands.
- **Verify** — how to confirm the fix worked.

### Before you start

1. **Identify your layer.** Most failures live in one of four places:
  - **Build/deploy** — the patched app itself won't launch or is "damaged."
  - **Anti-cheat** — the game launches but ACE kills it (`driver error 13`).
  - **Graphics** — the game reaches the engine but the screen is white/black/wrong.
  - **Performance** — it runs but is slow, hot, or freezes.
2. **Use the [Quick Triage](#3-quick-triage-decision-tree)** to jump to the right section.
3. **Capture a log** before changing anything, so you have a baseline. See [§10](#10-debugging-procedures--log-analysis).
4. **Change one thing at a time.** The three independent dials are:
   1. The game's renderer (DX11 vs Vulkan/DX12) — **must be DX11** for the stable path.
   2. The bottle's graphics backend (`CX_GRAPHICS_BACKEND`: `d3dmetal` / `dxmt` / `dxvk`).
   3. The DLL overrides / mod chain.

### Key paths you will use

| What | Path |
|---|---|
| Patched app | `/Applications/CrossOver_Endfield_Patch.app` |
| CrossOver root (`$CXR`) | `/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver` |
| Bottle | `~/Library/Application Support/CrossOver/Bottles/Arknights Endfield` |
| Bottle config | `…/Bottles/Arknights Endfield/cxbottle.conf` |
| Game folder | `…/Bottles/Arknights Endfield/drive_c/Program Files/GRYPHLINK/games/Arknights Endfield/` |
| Vulkan pipeline cache | `…/drive_c/users/crossover/AppData/LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin` |
| EFMI mod folder | `…/drive_c/users/crossover/AppData/Roaming/XXMI Launcher/EFMI/` |

---

## 2. System Requirements & Pre-Flight Checks

Most "it won't work" reports are a missing prerequisite. Verify these **before** debugging anything else.

### 2.1 Hardware requirements

| Requirement | Minimum | Notes |
|---|---|---|
| **CPU** | Apple Silicon (M-series) | **Intel is not supported.** The patched Wine is x86_64 and runs under Rosetta 2. |
| **Cooling** | Actively cooled Mac | **MacBook Air is OFF-LIMITS** (no fan). Sustained Rosetta translation thermal-throttles into heavy stuttering and freezes. Use a MacBook Pro, Mac Studio, or Mac mini. |
| **RAM** | 16 GB (playable) / 24 GB+ (comfortable) | Performance is **CPU + RAM bound, not GPU bound**. See [§7.4](#74-the-memory-pressure-freeze-16-gb-macs). |

> **Tested reference machine:** Apple **M4 Pro** (12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — ~60 FPS on Medium at 100% render scale. Also tested on M3 / macOS 26.5 and base M4 / 16 GB.

### 2.2 Software requirements

| Requirement | Version | How to check |
|---|---|---|
| **macOS** | 15 (Sequoia) or newer | `sw_vers` |
| **Rosetta 2** | Installed | `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3 exactly** (licensed) | `defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString` |
| **Xcode CLT** | Installed | `xcode-select --install` |
| **Homebrew** | Installed (Apple Silicon, `/opt/homebrew`) | `brew --version` |
| **The game** | Licensed, via Gryphline launcher | — |
| **Disk / time** | ~5 GB build tree; ~10–60 min build | — |
| **GPTK4** | *(optional)* | Apple's Game Porting Toolkit 4 — see [§8.3](#83-gptk4-optional-advanced) |

### 2.3 Pre-flight verification commands

Run these to confirm your environment is correct. Each one maps to a specific failure mode:

```bash

# 1. macOS version (must be 15+)

sw_vers

# 2. CPU architecture (must be arm64)

uname -m

# 3. Rosetta 2 present? (install if missing)

arch -x86_64 /usr/bin/true 2>/dev/null && echo "Rosetta OK" || \
  softwareupdate --install-rosetta --agree-to-license

# 4. CrossOver version (must be 26.3)

defaults read /Applications/CrossOver.app/Contents/Info CFBundleShortVersionString

# 5. Bundled Wine arch (must be x86_64 — the int3 anti-cheat hack only compiles into x86_64)

file /Applications/CrossOver.app/Contents/SharedSupport/CrossOver/bin/wineserver

# 6. Homebrew + Xcode CLT

brew --version && xcode-select -p
```python

### 2.4 Common pre-flight failures

| Symptom | Cause | Fix |
|---|---|---|
| `arch: Unknown architecture x86_64` | Rosetta 2 not installed | `softwareupdate --install-rosetta --agree-to-license` |
| `wineserver` reports `arm64` | Wrong CrossOver build / native arm64 preview | Use the **x86_64** CrossOver 26.3 release. The anti-cheat `int3` hack is `#ifdef __x86_64__` and will not exist in a native arm64 build. |
| CrossOver reports a version other than 26.3 | ABI mismatch | Install CrossOver
