# Endfield_FineWine — Overview

> **Run Arknights: Endfield on Apple Silicon macOS.** This project provides two complementary solutions to run the Windows version of Arknights: Endfield on Macs with Apple Silicon (M-series) processors.

---

## 🎯 What This Project Does

Arknights: Endfield uses **ACE (Anti-Cheat Expert)** anti-cheat and **VMProtect/TenProtect** protection, which prevent it from running on macOS through standard Wine/CrossOver. This project solves that by providing:

| Solution | Description | Best For |
|----------|-------------|----------|
| **FineWine (Standalone)** | A complete, self-contained menu bar app with its own Wine runtime (ARM64 Wine + FEX for x64 translation + DXMT for Direct3D 11 on Metal). **No CrossOver license required.** | Users who want a simple, standalone solution without purchasing CrossOver |
| **FineWine Patcher** | Patches a **licensed copy of CrossOver 26.3** to add the necessary fixes for ACE anti-cheat and VMProtect. Your original CrossOver remains untouched. | Users who already own CrossOver and want the most tested/compatible path |

---

## ⚡ Quick Comparison

| Feature | FineWine (Standalone) | FineWine Patcher |
|---------|----------------------|------------------|
| **CrossOver Required** | ❌ No | ✅ Yes (26.3, licensed) |
| **Rosetta 2 Required** | ❌ No (uses FEX for x64) | ✅ Yes (for x64 variant) |
| **macOS Version** | 26 (Tahoe) or newer | 15 (Sequoia) or newer |
| **Current State** | Beta | Established/Production |
| **Anti-Cheat Support** | ✅ ACE passes | ✅ ACE passes |
| **Graphics Backend** | DXMT (D3D11→Metal) | D3DMetal / DXMT / DXVK |
| **32-bit Support** | ❌ No | ❌ No (CrossOver 26.3+ dropped 32-bit) |

---

## 🚀 Quick Start

### FineWine (Standalone) — No CrossOver Needed

```bash

# 1. Download latest release

# https://github.com/stoicswe/Endfield_FineWine/releases

# 2. Unzip and move to Applications

unzip FineWine-*.zip
mv FineWine.app /Applications/

# 3. Open FineWine from Applications (menu bar app)

# 4. Create a new prefix → Choose "Arknights: Endfield" profile

# 5. Right-click prefix → "Run Installer…" → Select Gryphline launcher installer

# 6. Launch game from menu bar or create a shortcut app

```bash

### FineWine Patcher — Requires CrossOver 26.3 License

```bash

# Prerequisites

softwareupdate --install-rosetta --agree-to-license  # Install Rosetta 2

# Install licensed CrossOver 26.3 from codeweavers.com

# 1. Download FineWine Patcher from releases

# 2. Open FineWine Patcher.app

# 3. Choose "Automated Setup…" — it handles everything:

# - Creates patched CrossOver copy

# - Optionally installs GPTK4/D3DMetal 4

# - Creates the bottle

# - Starts the Gryphline installer

# 4. Launch game from patched CrossOver's bottle page → "Launch with DirectX 11"

```html

> **⚠️ Critical:** Patch CrossOver **first**, then create the bottle and install the launcher **from the patched app**. CrossOver stamps launchers with the creating app's bundle ID — launchers made in stock CrossOver will open stock CrossOver.

---

## 🏗️ How It Works (Technical Summary)

The solution combines **three independent fixes** that together allow Endfield to run:

### 1. Rosetta 2 Bug Fixes (Novel Discoveries)

Two bugs in Apple's Rosetta 2 x86_64→ARM64 translation were found and fixed in Wine's signal handler (`dlls/ntdll/unix/signal_x86_64.c`):

| Bug | Problem | Fix |
|-----|---------|-----|
| **Multi-byte NOP fault** | VMProtect emits `0F 1F` NOPs; Rosetta incorrectly faults on them | Decode instruction length and skip (`RIP` advance) |
| **Privileged instruction mis-classification** | ACE reads `CR3` register (`mov rbx, cr3`); Rosetta raises invalid opcode instead of `#GP` | Detect privileged instructions via `is_privileged_instr()` and deliver `EXCEPTION_PRIV_INSTRUCTION` |

### 2. Anti-Cheat Patches (Ported from dw-proton)

Linux's **dw-proton** (Dawn Winery) solved ACE on Linux. These patches were ported to CrossOver's Wine 11.0:

- **`ntoskrnl.exe` backports (17 functions):** `KeAcquireGuardedMutex`, `PsGetProcessSessionId`, `PsGetProcessImageFileName`, `MmGetPhysicalMemoryRanges`, etc.
- **`KiUser*Dispatcher` int3 spoof:** Returns `int3` stubs for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` to defeat VMProtect/TenProtect hooks
- **`NtDelayExecution` QPC timing:** High-resolution waits via `QueryPerformanceCounter` for ACE timing checks

### 3. Surgical Module Swap

Instead of replacing all of CrossOver, only **three core modules** are swapped into a copy:

| Module | Path in CrossOver | Contains |
|--------|-------------------|----------|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta fixes + QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | Int3 dispatcher spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel function backports |

All other libraries (graphics, audio, fonts, TLS) remain stock CodeWeavers binaries.

---

## 📊 Performance Expectations

> **Tested on:** Apple M4 Pro (12-core, 24 GB), macOS 27.0, CrossOver 26.3

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | Max Settings, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal) | Medium, 100% render scale | ~60 FPS |
| Base M3 (8-core, 24 GB) | Custom, capped 60 FPS, 1080p-class | ~45–60 FPS |
| Base M1/M2/M3/M4 (16 GB) | Medium/Low, DXMT + TAAU | ~45–60 FPS |
| **MacBook Air (any chip)** | ❌ **Not recommended** — no active cooling | — |

### Key Performance Notes

- **DXMT + `-force-d3d11` is the recommended path** — uses ~8–12 GB RAM vs D3DMetal's ~16 GB
- **GPTK4 (Game Porting Toolkit 4) highly recommended** — provides D3DMetal 4, MetalFX frame generation, HDR
- **CrossOver 26.3's bundled DXMT 0.80 has an NGX bug** — use **TAAU** or **AMD FSR3** for upscaling (DLSS broken until [3Shain/dxmt#235](https://github.com/3Shain/dxmt/pull/235) is included)
- **CPU and RAM bound, not GPU** — Rosetta 2 JIT overhead + Unity IL2CPP main thread + unified memory pressure
- **Expect ~90°C on sustained play** — active cooling required (MacBook Pro, Mac Studio, Mac mini)

---

## 📚 Documentation Index

### User Guides (Start Here)

| Document | Description |
|----------|-------------|
| **[Installation Guide](installation.md)** | Complete setup: build, deploy, create bottle, install game, launch |
| **[Graphics & Performance](graphics-performance.md)** | Backend selection (D3DMetal/DXMT/DXVK), GPTK4 installation, renderer choices |
| **[Troubleshooting](troubleshooting.md)** | Common failures: damaged bundle, white screen, error 1114, launcher crashes |
| **[16 GB Mac Performance](14-performance-on-16gb-macs.md)** | Memory-constrained Macs: settings, freeze recognition, Vulkan alternative |

### Technical Deep Dives

| Document | Description |
|----------|-------------|
| **[Technical Architecture](technical.md)** | Rosetta fixes, anti-cheat patches, module swap, graphics pipeline |
| **[FineWine Runtime Format](finewine-runtime-format.md)** | Describing custom Wine builds for the standalone app |
| **[NotProton Integration](notproton.md)** | Running via Steam with NotProton compatibility tool |

### Engineering Write-ups (Project History)

| Document | Description |
|----------|-------------|
| **[Working Solution](project-information/13-working-solution.md)** | The complete solution: both Rosetta fixes, full patch set, deployment |
| **[ACE-CORE Regression](project-information/14-ace-core-regression.md)** | Oct 2026 driver update that broke launch; root cause and fix |
| **[Stage 1 Protector Fault](project-information/12-stage1-protector-fault.md)** | VMProtect/0F 1F NOP fault investigation and fix |
| **[Launcher QtWebEngine Crash](project-information/15-launcher-qtwebengine-crash.md)** | Unresolved: Chromium renderer crash in Gryphline launcher |
| **[D3DMetal Glue Mismatch](project-information/18-d3dmetal-glue-mismatch.md)** | Fixed: D3DMetal 4.0b3 framework over 3.0 DLLs crash |
| **[ARM Wine 11.21](project-information/19-arm-wine-11.21.md)** | CrossOver ARM preview status, ACE on ARM, world-load crash fix |

---

## ⚠️ Important Warnings

> **Scope & Ethics:** This is compatibility work (like Valve's Proton on Linux) — **no in-game advantage, no modified game logic, no DRM circumvention**. You must own the game. Running in an unsupported configuration may violate Terms of Service. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

> **Risk Disclaimer:** Both solutions provided as-is. Neither bypasses anti-cheat — they change the Wine environment so the game's own anti-cheat services run uninterrupted. **Using them is your choice and the risk is yours.**

> **No Redistribution:** This repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game files.

---

## 🔗 Related Repositories & Resources

| Resource | Link |
|----------|------|
| **Project Website** | [endfield-finewine.web.app](https://endfield-finewine.web.app) |
| **GitHub Repository** | [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |
| **Releases (Downloads)** | [GitHub Releases](https://github.com/stoicswe/Endfield_FineWine/releases) |
| **FineWine App Source** | [`finewine-app/`](finewine-app/README.md) |
| **Patcher App Source** | [`patcher-app/`](patcher-app/README.md) |
| **Wine Patches** | [`patches/`](patches/README.md) |
| **Build/Deploy Scripts** | [`scripts/`](scripts/README.md) |
| **Contributing Guide** | [CONTRIBUTING.md](CONTRIBUTING.md) |

---

## 🤝 Contributing

Contributions welcome! Areas where help is needed:

- **Build/deploy script improvements** — more robust, better error handling
- **Testing on more Apple Silicon chips** — M1/M2/M3/M4 variants, Pro/Max/Ultra
- **macOS version testing** — Sequoia (15), Tahoe (26), future versions
- **Documentation improvements** — clearer steps, more screenshots, translations
- **Upstreaming Rosetta fixes** — the two signal-handling fixes are general CrossOver-on-Apple-Silicon bugs (reference: WineHQ Bug 45083)

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## 📄 License

This project is provided under the terms specified in the repository. The Wine patches are LGPL-2.1 (same as Wine). The FineWine app and Patcher app have their own licenses — see their respective READMEs.

**Third-party components:** This project builds upon Wine, CrossOver, DXMT, FEX, MoltenVK, and GPTK — each with their own licenses. See [patches/README.md](patches/README.md) for the full inventory.

---

*Last updated: 2026-09-23 | Verified on M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0) and M3 (macOS 26.5)*
