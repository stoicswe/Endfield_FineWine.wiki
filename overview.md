# Endfield_FineWine

[![build](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/build.yml)
[![nightly](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/nightly.yml)
[![Generate Wiki Documentation](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml/badge.svg)](https://github.com/stoicswe/Endfield_FineWine/actions/workflows/update-wiki.yml)

> **Run *Arknights: Endfield* on an Apple Silicon Mac** through a custom‑patched CrossOver Wine.  
> This project provides the compatibility edits needed to bring the game to a near‑native macOS gaming experience.  
> Patches from the `DW‑Proton` project are used as the basis for getting the game's VMProtect/TenProtect armor, the **ACE anti‑cheat**, and rendering commands to run properly on macOS.  
> This project does **NOT** bypass anticheat, but rather adjusts the CrossOver env to allow for Endfield's anticheat services to run uninterrupted.

⚠️ These patches for CrossOver are provided **as‑is**. Using this tool means you accept the risks associated with running the game in an unsupported configuration.

---

## 1. What This Project Is

Endfield_FineWine is a set of **Wine patches**, **scripts**, and **documentation** that together allow *Arknights: Endfield* to launch, pass its anti‑cheat, and render on Apple Silicon Macs when running inside CrossOver.

- **It does NOT contain** CrossOver, Wine, Apple’s Game Porting Toolkit, or the game itself – you must bring your own licensed copies.
- **Scope & ethics:** This is compatibility work (the same category as Valve’s Proton on Linux). No in‑game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. The project is not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 2. Status ✅ Working

**Verified on:**
- Apple **M4 Pro** (24 GB, macOS 27.0, CrossOver 26.3.0) – **120 FPS on Max settings** using DXMT + `-force-d3d11`
- Apple **M3** / macOS 26.5
- Base **M4** with 16 GB (playable, memory‑limited – see [14‑performance‑on‑16gb‑macs](docs/performance.md))

The game reaches the login screen and is fully playable. The latest late‑2026 `ACE‑CORE` regression is fixed (see [14‑ace‑core‑regression](docs/project-information/14-ace-core-regression.md)).

---

## 3. Key Features

| Feature | Description |
|---------|-------------|
| **Two novel Rosetta 2 bug fixes** | Skip multi‑byte `0F 1F` NOP faults; deliver `EXCEPTION_PRIV_INSTRUCTION` for privileged `mov cr3` probes. |
| **dw‑proton anti‑cheat port** | 17 `ntoskrnl.exe` kernel backports, `KiUser*Dispatcher` int3 spoofer, high‑resolution QPC timing loops. |
| **ACE‑CORE support** | Additional `ace‑core/` patches handle the late‑2026 driver, including `DriverInit` return‑address kernel bits and an `lsass.exe` stub. |
| **Surgical module swap** | Only 3 (now 5) Wine modules are swapped into CrossOver; the rest stays stock. |
| **Graphics translation** | DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not alter DXMT rendering. |
| **Optional GPTK4** | Apple’s Game Porting Toolkit 4 can be installed for a newer D3DMetal backend (macOS 27 only). |
| **Mod‑injection research** | Documentation and experiment plan for getting XXMI/EFMI mods working in the bottle (no code changes yet). |

---

## 4. How It Works (High‑Level)

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys / ACE-CORE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking (tpshell workaround)| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17+ backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

1. **Rosetta 2 signal fixes** – in `dlls/ntdll/unix/signal_x86_64.c`, two bugs in how Apple’s Rosetta 2 translates x86_64 exceptions are corrected.
2. **dw‑proton anti‑cheat port** – `ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoofer, and QPC timing.
3. **ACE‑CORE additions** – `DriverInit` return‑address kernel bits, `lsass.exe` stub, MDL/section‑view implementations.
4. **Surgical module swap** – only the patched `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`, `lsass.exe`, and `wineboot.exe` are swapped into a copy of CrossOver.
5. **Graphics** – DXMT (D3D11→Metal) is the recommended backend; GPTK4/D3DMetal is optional.

---

## 5. Quick Start

### Using the Patcher.app (easiest)

1. Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Run the `FineWine Patcher.app` – it will patch a copy of CrossOver 26.3, install optional GPTK4 if you mount the Apple DMG, and create the `Arknights Endfield` bottle.
3. Open the generated `Arknights Endfield.app` (or use `scripts/launch-endfield.sh` to start the game directly).

### Manual Build & Installation

> **Requirements:** Apple Silicon (M‑series), macOS 15+ (tested on 27.0 / 26.5), Rosetta 2, CrossOver 26.3 (licensed), Xcode CLT, Homebrew.

```bash

# 1. Clone and build the patched Wine

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all          # deps -> fetch -> patch -> configure -> build

# 2. Deploy into a copy of CrossOver

./scripts/swap-into-crossover.sh     # creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create the game bottle

./scripts/create-bottle.sh           # "Arknights Endfield" (Win11 64-bit, D3DMetal + DLSS + MSync)

# 4. Install the Gryphline launcher into the bottle via CrossOver's GUI,

# then install/update/play the game.

# 5. Run the game

open /Applications/CrossOver_Endfield_Patch.app

# OR double-click the generated "Arknights Endfield.app" beside it.

# OR use the direct launch script:

./scripts/launch-endfield.sh
```text

Full details: **[docs/installation.md](docs/installation.md)**.

---

## 6. Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M‑series). **Intel not supported.** |
| **macOS** | 15 (Sequoia) or newer; tested on 27.0 / 26.5. |
| **Rosetta 2** | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover). |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on a 10‑core M4, longer on fewer cores. |
| **GPTK4** *(optional)* | Apple’s Game Porting Toolkit 4 for best performance (120 FPS, ~50% RAM reduction) – see [graphics‑performance.md](docs/graphics-performance.md). |

---

## 7. Performance

| Mac Tier | Configuration | Expected FPS |
|----------|---------------|--------------|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + TAAU | **~120 FPS** |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + TAAU | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** – no active cooling | – |

> **Note:** Gameplay is **CPU + RAM bound**, not GPU. Rosetta 2 JIT overhead pegs at least one core at ~100% sustained. Expect ~90 °C thermals on actively cooled machines. Quit background apps before launching.

Full breakdown: **[docs/performance.md](docs/performance.md)**.

---

## 8. Technical Architecture (Under The Hood)

For a deep dive into the implementation, see **[docs/technical.md](docs/technical.md)**. Key points:

- **Two novel Rosetta 2 bug fixes** in `signal_x86_64.c`.
- **dw‑proton anti‑cheat port** – 17 `ntoskrnl.exe` backports, `KiUser*Dispatcher` int3 spoof, QPC timing.
- **ACE‑CORE additions** – `DriverInit` return‑address kernel bits, `lsass.exe` stub, MDL/section‑view implementations.
- **Surgical module swap** – only the patched `ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`, `lsass.exe`, and `wineboot.exe` are swapped; the rest stays stock.
- **Graphics translation** – DXMT (`-force-d3d11`) is its own D3D11→Metal path; GPTK4/D3DMetal changes do not alter DXMT rendering.

---

## 9. Documentation Index

### User Guides

| Doc | What it covers |
|-----|----------------|
| **[installation.md](docs/installation.md)** | Full requirements, building the patched Wine, deploying it into CrossOver (scripted + manual), creating the bottle, installing the game, running it, debug logging. |
| **[graphics-performance.md](docs/graphics-performance.md)** | The DirectX‑11 rule, backend selection (D3DMetal/DXMT/DXVK), and the optional GPTK4 upgrade. |
| **[troubleshooting.md](docs/troubleshooting.md)** | Common failures and fixes (damaged bundle, white screen, error 1114, …). |
| **[14-performance-on-16gb-macs.md](docs/14-performance-on-16gb-macs.md)** | Measured memory/CPU/GPU behaviour on a 16 GB M4, the memory‑pressure freeze, settings that play well. |

### Engineering Reference

| Doc | What it covers |
|-----|----------------|
| **[13-working-solution.md](docs/project-information/13-working-solution.md)** | ✅ **Start here.** The two Rosetta fixes, the full patch set, the deploy, and the graphics/rpath lessons learned after it worked. |
| **[14-ace-core-regression.md](docs/project-information/14-ace-core-regression.md)** | **Root cause found (Oct 2026).** The new `ACE-CORE*.sys` driver bugcheck (`0x65636157`) on the `DriverInit` return address not being a kernel address, and the downstream fix. |
| **[15-launcher-qtwebengine-crash.md](docs/project-information/15-launcher-qtwebengine-crash.md)** | ⚠️ **UNRESOLVED.** The Gryphline launcher's Chromium renderer crashes under Wine (`0xe0000008`). Workaround: `scripts/launch-endfield.sh`. |
| **[10-milestone-1-results.md](docs/project-information/10-milestone-1-results.md)** | The real failure signature captured on stock CrossOver (the stage‑1 protector loop). |
| **[11-linux-vs-macos-comparison.md](docs/project-information/11-linux-vs-macos-comparison.md)** | Linux‑vs‑macOS log comparison: why the dw‑proton patches were necessary‑but‑not‑sufficient. |
| **[12-stage1-protector-fault.md
