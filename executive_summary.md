# Executive Summary

FineWine is a compatibility layer project that brings Windows games—most notably **Arknights: Endfield**—to Apple Silicon Macs. The repository holds two complementary projects that share this goal: a standalone menu bar application with its own Wine runtime, and a patcher that adapts a licensed copy of CodeWeavers CrossOver to run Endfield and its ACE anti-cheat.

> [!NOTE]
> This page is the executive summary for the **Project History** section of the FineWine wiki. It provides a high-level overview of what the project is, what it has achieved, and where to find detailed documentation. For step-by-step installation, see the [installation guide](../installation.md). For technical internals, see [technical architecture](../technical.md).

---

## Project Overview

| | FineWine (standalone) | FineWine Patcher |
|---|---|---|
| **What it is** | A menu bar app with its own Wine runtime | An app that patches a licensed copy of CrossOver |
| **Games supported** | Many; tested include Arknights: Endfield, Control Resonant, Zenless Zone Zero, Genshin Impact, Cities: Skylines II, Minecraft and Roblox | Arknights: Endfield only |
| **Needs CrossOver** | No | Yes, version 26.3 (licensed) |
| **Needs Rosetta 2** | No (x64 code runs through FEX) | Yes, for the x64 variant |
| **macOS requirement** | 26 or newer | 15 or newer |
| **Current state** | Beta | The established way to play Endfield |
| **Details** | [finewine-app/README.md](finewine-app/README.md) | [patcher-app/README.md](patcher-app/README.md) |

### What FineWine does

FineWine lets you run Windows games on Apple Silicon (M1, M2, M3, M4 and later Macs) without needing a Windows license, Boot Camp, or a virtual machine. It translates Windows API calls into macOS equivalents and runs x86/x64 Windows code through emulation or translation layers.

- **FineWine (standalone)** bundles Wine 12 (native ARM64), FEX (for x64/x86 Windows code), DXMT (Direct3D 10/11 → Metal), KosmicKrisp or MoltenVK (Vulkan → Metal), and vkd3d-proton (Direct3D 12 → Vulkan). It needs neither CrossOver nor Rosetta 2.
- **FineWine Patcher** takes your licensed CrossOver 26.3 and swaps in patched Wine modules so that Endfield's protector and ACE anti-cheat can run on macOS as they do on Windows. Your original CrossOver installation is never modified.

**Project website:** [endfield-finewine.web.app](https://endfield-finewine.web.app)  
**Repository:** [github.com/stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)

---

## What FineWine Achieves

### Running Arknights: Endfield on macOS

Endfield was previously rated *"Installs, Will Not Run"* on macOS because three independent layers blocked it:

1. **The VMProtect / TenProtect protector layer** (`EndfieldBase.dll`)
2. **ACE (Anti-Cheat Expert)** — user-mode components and a kernel driver
3. **The graphics translation pipeline** (Unity IL2CPP rendering through D3DMetal or DXMT)

FineWine solves all three:

- Two novel **Rosetta 2 signal-handling fixes** let the protector and ACE's anti-VM probes run without crashing.
- A port of the Linux **dw-proton** anti-cheat patches implements the Windows kernel functions ACE expects.
- A surgical **module swap** replaces only the changed Wine modules inside a copy of CrossOver, leaving the rest of the application (graphics, fonts, TLS) as stock CodeWeavers binaries.

### Games tested with FineWine (standalone)

- Arknights: Endfield
- Control Resonant
- Zenless Zone Zero
- Genshin Impact
- Cities: Skylines II
- Minecraft
- Roblox

### Performance highlights

Measured on an Apple **M4 Pro** (MacBook Pro, 12-core CPU, 24 GB RAM), macOS 27.0:

| Configuration | Expected FPS | Notes |
|---|---|---|
| Patched CrossOver, Max settings, DXMT + `-force-d3d11` | ~120 FPS | Occasional minor stutters |
| Base M1–M4 (16 GB), Medium/Low, DXMT + `-force-d3d11` | ~45–60 FPS | CPU and RAM bound |
| FineWine standalone, D3D11 frame of 10,000 draws | 6.0 ms (ARM64) / 8.3 ms (x64 via FEX) | Layer-level measurement on M3 |

> [!NOTE]
> **MacBook Air is supported** with 16 GB of RAM or more recommended, but it has no fan and will thermal-throttle under sustained load. Actively cooled Macs (MacBook Pro, Mac Studio, Mac mini) are recommended for long play sessions.

---

## Technical Approach

### Architecture summary

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Protector["Protector (VMProtect / TenProtect)"]
    Protector -->|"0F 1F multi-byte NOPs"| RosettaFix1["Rosetta fix 1: skip NOP faults"]
    RosettaFix1 --> ACE["ACE anti-cheat (kernel driver)"]
    ACE -->|"mov cr3 privileged probe"| RosettaFix2["Rosetta fix 2: deliver PRIV_INSTRUCTION"]
    ACE -->|"Kernel routines"| Ntoskrnl["ntoskrnl.exe: em-backports + ace-core patches"]
    Game --> Unity["Unity engine renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal)"]
    DXMT --> Metal["Apple Silicon GPU (Metal)"]
```html

### Key innovations

| Innovation | What it does | Where documented |
|---|---|---|
| Rosetta 2 NOP skip | Decodes multi-byte `0F 1F` NOPs and advances `RIP` past them, preventing an exception-dispatch loop in VMProtect-protected code | [technical.md §2](technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes) |
| Rosetta 2 privileged-instruction fix | Delivers `EXCEPTION_PRIV_INSTRUCTION` for `mov reg, cr3` instead of `EXCEPTION_ILLEGAL_INSTRUCTION`, letting ACE's anti-VM check pass | [technical.md §2](technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes) |
| dw-proton ACE port | Implements `ntoskrnl.exe` exports, `KiUser*Dispatcher` int3 spoof, and QPC-based `NtDelayExecution` timing | [technical.md §3](technical.md#3-the-anti-cheat-port-from-linux-dw-proton) |
| Module swap | Swaps only patched Wine modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`, etc.) into CrossOver, keeping the rest stock | [technical.md §4](technical.md#4-the-module-swap) |
| Graphics pipeline | Recommends DXMT + `-force-d3d11` for the best balance of performance, memory use, and mod compatibility | [graphics-performance.md](graphics-performance.md) |

---

## Project History & Status

FineWine's engineering work is recorded as numbered notes in [`project-information/`](project-information/README.md), organized into three phases:

| Phase | Notes | Focus |
|---|---|---|
| **Research (00–09)** | [00–09](project-information/README.md#research-phase-0009) | Why ACE ran on Linux but not macOS, and the go/no-go plan |
| **Patched CrossOver (10–19)** | [10–19](project-information/README.md#the-patched-crossover-1019) | The fixes that got Endfield running on x64 and CrossOver ARM |
| **FineWine runtime & app (20–57+)** | [20–57+](project-information/README.md#finewine-runtime-2039) | The standalone app, its own Wine runtime, and Mac integration |

### Current status (2026-12-10)

- **FineWine Patcher:** Endfield is playable to the login screen and beyond. The October 2026 ACE-CORE driver update broke launching; the entry bug check is fixed, but a background watchdog (`"Tace"`) still stops the kernel-component services without affecting gameplay.
- **FineWine standalone:** Beta. Runs many games with its own ARM64 Wine runtime and FEX for x64 code. Wine 12.0-rc1 runtime with FEX-2612 is built and tested.
- **CrossOver ARM:** Playable but experimental. ACE's kernel drivers do not start on ARM; the game reaches the world on Vulkan without them.

---

## Quick Start

### Option 1: FineWine (standalone) — recommended for most games

1. Download the newest **FineWine** zip from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. Unzip it and move `FineWine.app` to `/Applications`.
3. Open it. FineWine lives in the menu bar; its main window opens from there.
4. Click **Add New** (**+**) → **New Prefix**, give it a name, and keep **FineWine Defaults**.
5. Right-click the prefix → **Run Installer…** and select the game's Windows installer.
6. Start a program from the list or menu bar. Use **Make Shortcut App** to add it to `~/Applications/FineWine`.

Full details: [finewine-app/README.md](finewine-app/README.md)

### Option 2: FineWine Patcher — for Arknights: Endfield via CrossOver

> [!IMPORTANT]
> **Fresh installs: order matters.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher from the patched app.

1. Install [CrossOver 26.3](https://www.codeweavers.com/crossover) (licensed) and Rosetta 2:
   ```bash
   softwareupdate --install-rosetta --agree-to-license
```bash
2. Download the newest **FineWine Patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and open it.
3. Choose **Automated Setup…**. It creates the patched copy, optionally installs GPTK4, creates the bottle, and starts the installer.
4. Start the game from the Gryphline launcher in the **patched** app with **Launch with DirectX 11**.

Full details: [installation.md](installation.md)

---

## Documentation Map

| If you want to… | Read |
|---|---|
| Install and run Endfield | [installation.md](installation.md) |
| Understand how the patches work | [technical.md](technical.md) |
| Choose graphics backends and tune performance | [graphics-performance.md](graphics-performance.md), [performance.md](performance.md) |
| Troubleshoot crashes, freezes, and graphics issues | [troubleshooting.md](troubleshooting.md) |
| Use FineWine standalone with other games | [finewine-app/README.md](finewine-app/README.md) |
| Run Endfield through Steam with NotProton | [notproton.md](notproton.md) |
| Build from source or contribute | [CONTRIBUTING.md](CONTRIBUTING.md), [scripts/README.md](scripts/README.md) |
| Read engineering write-ups in order | [project-information/README.md](project-information/README.md) |

---

## Scope & Ethics

> [!WARNING]
> Both FineWine and the FineWine Patcher are provided as-is. Neither bypasses anti-cheat: they change the Wine environment so that the game's own anti-cheat services run uninterrupted. Using them is your choice and the risk is yours.

- **Own the game.** This is compatibility work in the same category as Valve's Proton on Linux — no in-game advantage, no modified game logic, no DRM circumvention.
- Running a game in an unsupported configuration may violate its Terms of Service.
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.
- The repository does not contain or redistribute CrossOver, Apple's Game Porting Toolkit, or any game.

---

## Contributing & Support

PRs that improve the build and deploy scripts, the apps, and testing on more chips and macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs and are worth reporting to CodeWeavers (WineHQ bug 45083 is the reference).

To report a problem:

1. Capture a failure log with [`scripts/01-capture-failure.sh`](scripts/01-capture-failure.sh).
2. Include your macOS version, the exact CrossOver build (`defaults read /Applications/CrossOver.app/Contents/Info.plist CFBundleVersion`), and whether the previous FineWine Patcher release worked.
3. Open an issue on the [GitHub repository](https://github.com/stoicswe/Endfield_FineWine/issues).

---

## Related Documentation

- [README — Project overview and quick starts](../README.md)
- [Installation & setup](installation.md)
- [Technical architecture](technical.md)
- [Graphics & performance](graphics-performance.md)
- [Performance by Mac tier](performance.md)
- [Troubleshooting](tro
