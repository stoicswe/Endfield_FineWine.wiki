# Endfield_FineWine — Arknights: Endfield on Apple Silicon

> **Status (2026-09-23): ✅ Working** — Verified on Apple M4 Pro (24 GB, macOS 27.0, CrossOver 26.3.0), M3 / macOS 26.5, and base M4 with 16 GB (playable, memory-limited).

---

## What Is This?

**Endfield_FineWine** is a set of **patches to CrossOver's Wine**, plus **build/deploy scripts** and **documentation**, that enable running **Arknights: Endfield** (Gryphline/Hypergryph) on Apple Silicon Macs through a custom-patched CrossOver Wine.

| | |
|---|---|
| **Target** | Arknights: Endfield (Unity 2021.3.34f5, IL2CPP, 64-bit) |
| **Platform** | Apple Silicon (M-series) macOS 15+ (Sequoia/Tahoe) |
| **Runtime** | CrossOver 26.3 (licensed) + custom Wine 11.0 modules |
| **Anti-cheat** | ACE (Anti-Cheat Expert / TenProtect) — **fully passes** |
| **Graphics** | Apple D3DMetal (DirectX 11 → Metal) |
| **CodeWeavers rating** | Was *"Installs, Will Not Run"* — now **runs to login & gameplay** |

> **What this is NOT:** It does not contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game. You bring your own licensed copies. It does **not** bypass anti-cheat — it adjusts the Wine environment so Endfield's anti-cheat services run uninterrupted (same category as Valve's Proton on Linux).

---

## Quick Start

### Option 1: FineWine Patcher.app (Easiest)

Download the latest release from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases) and run the patcher GUI.

### Option 2: Manual Build & Deploy

```bash

# 1. Clone and build the patched Wine (~20–60 min on M-series)

git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all

# 2. Deploy into a copy of CrossOver 26.3

./scripts/swap-into-crossover.sh

# → Creates /Applications/CrossOver_Endfield_Patch.app

# 3. Create the game bottle (Win11 64-bit, D3DMetal + DLSS + MSync)

./scripts/create-bottle.sh

# 4. Install the Gryphline launcher into the bottle via CrossOver's GUI

# (download from endfield.gryphline.com)

# 5. Run the game — use the PATCHED app, not stock CrossOver

open /Applications/CrossOver_Endfield_Patch.app

# In the launcher: dropdown next to Start → "Launch with DirectX 11"

```text

**Full requirements & step-by-step guide:** [Installation Guide](installation.md)

---

## Hardware & Performance Snapshot

| Mac Tier | Settings | Expected FPS | Notes |
|---|---|---|---|
| **M4 Pro / M3 Pro / M4 Max (24 GB+)** | Medium, 100% render scale | ~60 FPS | Reference configuration |
| **Base M1/M2/M3/M4 (16 GB)** | Low / Very Low | 30–45 FPS | Memory-constrained; see [16 GB guide](14-performance-on-16gb-macs.md) |
| **MacBook Air (any chip)** | ❌ **Not recommended** | — | No active cooling → severe thermal throttling |

**Key characteristics:**
- **CPU-bound**, not GPU-bound — Rosetta 2 JIT + Unity IL2CPP main thread pegs 1 core at ~100%
- **Thermals:** Expect ~90 °C sustained on actively cooled machines (normal for Apple Silicon)
- **Unified memory pressure** is the real limit on 16 GB systems (game GPU allocations share system RAM)

---

## How It Works (Technical Highlights)

### Two Novel Rosetta 2 Bug Fixes

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` and address how Rosetta 2 delivers CPU exceptions for x86_64 code on ARM64:

1. **Multi-byte NOP fault (`0F 1F`)** — VMProtect/TenProtect emits `0F 1F` NOPs pervasively (100k+/launch). Rosetta incorrectly raises `EXCEPTION_ILLEGAL_INSTRUCTION`. **Fix:** decode the NOP length and advance `RIP` past it (zero side effects).
2. **Privileged instruction mis-classification (`mov cr3`)** — ACE's kernel driver reads `CR3` as an anti-VM probe. On Linux this delivers `#GP` → `EXCEPTION_PRIV_INSTRUCTION`; Rosetta delivers invalid-opcode → `EXCEPTION_ILLEGAL_INSTRUCTION`. **Fix:** detect privileged opcodes via Wine's `is_privileged_instr()` and deliver the correct exception code.

> Both are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title (cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

### Anti-Cheat Patch Port (from Linux dw-proton)

Ported the Dawn Winery (dw-proton) patches that make Endfield launch on Linux:

| Component | Purpose |
|---|---|
| **17 `ntoskrnl.exe` backports** | Implement/stub kernel functions ACE's driver calls (`KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`, etc.) |
| **`KiUser*Dispatcher` int3 spoof** | `kernel32.dll` returns `int3` stubs for `KiUserApcDispatcher`/`KiUserCallbackDispatcher` — defeats tpshell's dispatcher hook probe |
| **`NtDelayExecution` via QPC** | High-resolution busy-wait for timing-sensitive anti-cheat checks |

### Surgical Module Swap

Instead of replacing all of CrossOver, we build a **minimal 64-bit-only Wine** and swap only **three core modules** into a copy of `CrossOver.app`:

| Module | Contains |
|---|---|
| `lib/wine/x86_64-unix/ntdll.so` | Rosetta NOP-skip, `mov cr3` fix, QPC timing |
| `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 kernel function backports |

CrossOver provides everything else (D3DMetal, fonts, TLS, audio, windowing). The swap is automated in `scripts/swap-into-crossover.sh` and includes the critical `LC_RPATH` fix so `cxcompatdb.so` loads and D3DMetal initializes.

### Graphics Pipeline

```python
Endfield (DirectX 11) → CrossOver D3DMetal (Apple GPTK) → Metal Framework → Apple Silicon GPU
```python
- **DirectX 11 is required** — the game defaults to Vulkan/DX12, which fail under CrossOver 26.3 (DX12 → `vkd3d` can't compile DXIL shaders; Vulkan needs newer MoltenVK).
- Use the launcher's **"Launch with DirectX 11"** or `-force-d3d11`.
- Optional: **GPTK 4** (D3DMetal 4, Metal 4, MetalFX frame-gen) for macOS 27+ — see [Graphics & Performance](graphics-performance.md).

---

## Documentation Map

### User Guides (Start Here)

| Document | Covers |
|---|---|
| [Installation Guide](installation.md) | Full requirements, build, deploy, bottle creation, game install, launch, debug logging |
| [Graphics & Performance](graphics-performance.md) | DirectX 11 rule, backend selection (D3DMetal/DXMT/DXVK), optional GPTK4 upgrade |
| [Troubleshooting](troubleshooting.md) | Common failures: damaged bundle, white screen, error 1114, Vulkan black screen, etc. |
| [16 GB Mac Performance](14-performance-on-16gb-macs.md) | Measured memory/CPU/GPU, memory-pressure freeze, settings that play well |

### How It Works (The Solution)

| Document | Covers |
|---|---|
| [The Working Solution](13-working-solution.md) | ✅ **Start here.** Two Rosetta fixes, full patch set, deploy, graphics/rpath lessons |
| [Milestone 1 Results](10-milestone-1-results.md) | Real failure signature on stock CrossOver (stage-1 protector loop) |
| [Linux vs macOS Comparison](11-linux-vs-macos-comparison.md) | Why dw-proton patches were necessary-but-not-sufficient; macOS-specific stage-1 fault |
| [Stage 1 Protector Fault](12-stage1-protector-fault.md) | Investigation, hypotheses, root cause (Rosetta rejects plain NOP) |

### Subsystem Research (Engineering Reference)

| Document | Covers |
|---|---|
| [ACE Anti-Cheat & Endfield](01-ace-anticheat-and-endfield.md) | What ACE is, how Endfield ships it, what makes it launch under Wine |
| [dw-proton ACE Patches](02-dwproton-ace-patches.md) | Patch-level inventory: exact files, functions, code shape |
| [CrossOver Wine Architecture](03-crossover-wine-architecture.md) | `win32on64`, Rosetta 2, arm64 transition, bundle layout |
| [Building CrossOver Wine](04-building-crossover-wine.md) | Toolchain, dependencies, `./configure` flags, building from source |
| [Swapping into CrossOver](05-swapping-into-crossover.md) | CXPatcher mechanism, swapping, code-signing, SIP, quarantine |
| [Graphics & GPTK](06-graphics-and-gptk.md) | GPTK4/D3DMetal/DXMT/DXVK, Endfield's engine/renderers, backend keys |
| [Rosetta & Windows Spoofing](07-rosetta-and-windows-spoofing.md) | Rosetta 2 detection surface, Wine-hiding/OS-spoofing levers |

### Project History (Research Archive)

| Document | Covers |
|---|---|
| [Executive Summary](00-EXECUTIVE-SUMMARY.md) | Pre-work summary: blocker, Linux fix, macOS obstacles, go/no-go framework |
| [Risks & Unknowns](08-risks-unknowns-open-questions.md) | Ranked risk register, contradictions between sources |
| [Implementation Roadmap](09-implementation-roadmap.md) | Ordered de-risking milestone plan (milestones 0–1 done) |

### Reference

- [References](references.md) — Consolidated, deduplicated source list
- [Technical Architecture](technical.md) — Comprehensive technical overview with diagrams
- [Patches README](../patches/README.md) — Wine patch inventory + licensing (LGPL, dw-proton provenance)
- [Scripts README](../scripts/README.md) — Build/swap/bottle/launch/capture scripts
- [Patcher App README](../patcher-app/README.md) — FineWine Patcher.app GUI (SwiftPM)

---

## License & Ethics

| Component | License |
|---|---|
| **Scripts (`scripts/`) & Documentation (`docs/`, README)** | [MIT](LICENSE) |
| **Patches (`patches/`)** | **LGPL-2.1-or-later** (modifications to Wine) — MIT cannot relicense them |
| **Stage 2 dw-proton patches** | Retain upstream authors' rights (Dawn Winery project) |

**Ethics statement:** Own the game. This is compatibility work — no in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — Linux ACE/Endfield patches (stage 2)
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** & **[Wine](https://www.winehq.org/)** — Foundation
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal (Apache-2.0)
- **WineHQ Bug 45083** reporters — Prior art on Rosetta VMProtect problem

---

## Contributing

The two Rosetta signal-handling fixes are general CrossOver-on-Apple-Silicon bugs worth reporting to **CodeWeavers** (with Bug 45083 as reference). PRs to improve build/deploy scripts, packaging (e.g., CXPatcher-style overlay), and testing on more chips/macOS versions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Quick Links

- **GitHub Repository:** [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine)
- **Releases (Patcher.app):** [Latest Release](https://github.com/stoicswe/Endfield_FineWine/releases)
- **Issues / Bug Reports:** [GitHub Issues](https://github.com/stoicswe/Endfield_FineWine/issues)
- **Discussions:** [GitHub Discussions](https://github.com/stoicswe/Endfield_FineWine/discussions)

---

*Last updated: 2026-09-23 | Wiki generated from `docs/` via CI*
