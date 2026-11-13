# Executive Summary — Endfield_FineWine

> **Project History section · entry point.** This page is the high-level overview of the entire
> Endfield_FineWine project: what it set out to do, the wall it hit, how it was solved, and where
> the engineering record lives. It is written for readers at any level — you do not need to
> understand Wine internals to follow it. When a claim gets technical, a link points to the
> detailed write-up.

---

## What this project is

**Endfield_FineWine** runs **Arknights: Endfield** (Gryphline / Hypergryph, Tencent) on an
**Apple Silicon Mac** through a **custom-patched [CrossOver](https://www.codeweavers.com/crossover)
Wine**. It is a set of **patches**, **build/deploy scripts**, a **GUI patcher app**, and
**documentation** — it does **not** redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or
the game. You bring your own licensed copies of each.

When the work began, CodeWeavers rated the game *"Installs, Will Not Run"* and the community
consensus was that CrossOver + Endfield was impossible. This repository is the **first known working
setup**, plus the full engineering write-up of how it was found.

> [!NOTE]
> **Scope and ethics.** This is **compatibility work**, in the same category as Valve's Proton on
> Linux. The project does **not** bypass anti-cheat, modify game logic, grant any in-game advantage,
> or circumvent DRM. It adjusts the CrossOver environment so the game's own anti-cheat services can
> run uninterrupted. Running the game in an unsupported configuration may violate its Terms of
> Service; that risk is the user's. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers,
> or Apple. See [LICENSE](../LICENSE).

---

## The problem

*Arknights: Endfield* was blocked on macOS by **three independent layers**, all of which had to be
cleared before the game would even reach its login screen:

| # | Layer | Component(s) | Why it blocked macOS |
|---|---|---|---|
| 1 | **Protector armor** (VMProtect / TenProtect "tpshell") | `EndfieldBase.dll` | Rosetta 2 mishandles the protector's exception-based control flow |
| 2 | **ACE anti-cheat** (Anti-Cheat Expert = rebranded TenProtect) | `ACE-Base64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys` / `ACE-CORE*.sys` | Calls unimplemented `ntoskrnl.exe` kernel functions; probes the environment; expects real Windows kernel behavior |
| 3 | **Graphics translation** | Unity IL2CPP renderer (DirectX 11 / Vulkan) | Needs a working DirectX→Metal path |

The engine is **Unity 2021.3.34f5, IL2CPP** (confirmed at runtime — an early research assumption of
Unreal Engine 5 was wrong). Hypergryph heavily customized Unity's renderer, so the graphics path
needed specific attention.

---

## How it was solved (the short version)

The solution combines **four things**:

1. **Two novel Rosetta 2 signal-handling bug fixes** — the genuinely new discovery. Both live in
   Wine's `dlls/ntdll/unix/signal_x86_64.c`:
  - **Bug 1 — Rosetta faults on a plain NOP.** VMProtect emits multi-byte `0F 1F` NOPs by the
     hundred-thousand; Rosetta raises an illegal-instruction fault on them, causing an infinite
     "collided unwind" loop and stack overflow. Fix: decode the NOP length and skip `RIP` past it.
  - **Bug 2 — Rosetta mis-classifies a privileged instruction.** ACE's driver reads `mov rbx, cr3`
     as an anti-VM probe. On real hardware this is a `#GP` → `EXCEPTION_PRIV_INSTRUCTION`; under
     Rosetta it arrived as `EXCEPTION_ILLEGAL_INSTRUCTION`, so ACE failed with **"driver error 13."**
     Fix: detect the privileged opcode and deliver `EXCEPTION_PRIV_INSTRUCTION`, matching Linux.

2. **A port of the Linux [dw-proton (Dawn Winery)](https://dawn.wine/) anti-cheat patches** to
   CrossOver's Wine 11.0:
  - **17 `ntoskrnl.exe` kernel backports** (e.g. `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`,
     `PsReferencePrimaryToken`, `MmGetPhysicalMemoryRanges`).
  - **`KiUser*Dispatcher` int3 spoof** in `kernel32.dll` — returns an `int3` stub for
     `KiUserApcDispatcher` / `KiUserCallbackDispatcher` to satisfy the tpshell hook.
  - **High-resolution QPC timing** for `NtDelayExecution` (ACE is timing-sensitive).

3. **A surgical module swap** — instead of rebuilding all of CrossOver, only **three modules** are
   replaced (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`), plus an `LC_RPATH` fix so
   `cxcompatdb.so` loads and the graphics backend initializes.

4. **A DirectX 11 graphics path** — run the game with `-force-d3d11` on the **DXMT** backend for the
   best performance and lowest memory use.

The result: the game gets **past the protector, past ACE, and renders through Apple's D3DMetal /
DXMT to Metal** — login screen and gameplay.

---

## How it works (architecture at a glance)

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys / ACE-CORE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 to Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```javascript

The full architectural deep dive is in **[technical.md](technical.md)**.

---

## Real-world performance

Tested on an Apple **M4 Pro** (12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3:

| Metric | Result |
|---|---|
| **Frame rate** | **~120 FPS on Max settings** (DXMT + `-force-d3d11` + TAAU) |
| **RAM usage** | ~8–12 GB (DXMT) vs ~16 GB (D3DMetal) — up to ~50% less |
| **Thermals** | ~90 °C under sustained play (normal for this workload) |
| **Bottleneck** | **CPU + RAM bound, not GPU** (Rosetta JIT + Unity main thread) |

> [!WARNING]
> **MacBook Air is off-limits** — no active cooling, so it thermal-throttles into heavy stuttering.
> An actively cooled Mac (MacBook Pro, Mac Studio, Mac mini) is required.

Full breakdown, per-chip FPS targets, and tuning tips: **[performance.md](performance.md)** and
**[14 — Performance on 16 GB Macs](project-information/14-performance-on-16gb-macs.md)**.

---

## Project history — the research arc

The engineering record is preserved as a numbered document series. It shows how the project was
de-risked: each phase produced evidence that decided whether the next (more expensive) phase was
worth starting.

| Phase | Date | What happened | Record |
|---|---|---|---|
| **Research / planning** | 2026-07 | Failure signature captured; two-stage model identified (protector fault → ACE init) | [08 — Risks](project-information/08-risks-unknowns-open-questions.md), [09 — Roadmap](project-information/09-implementation-roadmap.md) |
| **Milestone 1** | 2026-07-14 | Real failure captured: protector exception loop in `EndfieldBase.dll`, *before* ACE loads | [10 — Milestone 1 results](project-information/10-milestone-1-results.md) |
| **Linux vs macOS** | 2026-07-14 | dw-proton patches proven necessary-but-not-sufficient; macOS-specific stage-1 fault isolated | [11 — Linux vs macOS](project-information/11-linux-vs-macos-comparison.md) |
| **Stage 1 solved** | 2026-07-14 | Root cause found: Rosetta rejects a plain NOP; `0F 1F` skip fix | [12 — Stage 1 protector fault](project-information/12-stage1-protector-fault.md) |
| **Working solution** ✅ | 2026-07-14 | Game reaches login on macOS; full patch set + deploy documented | [13 — Working solution](project-information/13-working-solution.md) |
| **ACE-CORE regression** | 2026-10 | New `ACE-CORE*.sys` driver bugchecked (`0x65636157`); root-caused and fixed | [14 — ACE-CORE regression](project-information/14-ace-core-regression.md) |
| **Polish & regressions** | 2026-09 → 11 | Launcher crash, black margin, D3DMetal glue mismatch, ARM experiments | [15](project-information/15-launcher-qtwebengine-crash.md)–[19](project-information/19-arm-wine-11.21.md) |

> [!NOTE]
> **On the historical executive summary.** The original research-phase summary
> ([00 — Executive Summary](project-information/00-EXECUTIVE-SUMMARY.md)) is kept for the record but
> is **superseded** — it predates the working solution and contains at least one known error (it
> says Unreal Engine 5; the engine is Unity IL2CPP). This page is the current, authoritative
> overview.

---

## Current status

| Area | Status |
|---|---|
| **Core game (x86_64 under Rosetta 2)** | ✅ **Working** — launches, passes ACE, renders, playable |
| **Two Rosetta 2 fixes** | ✅ Solved; worth upstreaming to CodeWeavers (cf. WineHQ Bug 45083) |
| **ACE-CORE regression (Oct 2026)** | ✅ Entry bugcheck fixed; residual `"Tace"` watchdog is cosmetic (gameplay unaffected) |
| **Graphics** | ✅ DX11 via DXMT recommended; Vulkan via patched MoltenVK works; DX12 broken |
| **CrossOver ARM (native arm64)** | 🔄 Experimental — game loads into the world on Vulkan; ACE drivers still don't start |

Verified on Apple **M4 Pro** (24 GB, macOS 27.0, CrossOver 26.3.0), **M3** (macOS 26.5), and a base
**M4 with 16 GB** (playable, memory-limited).

---

## Where to go next

**To get the game running:**
- **[installation.md](installation.md)** — requirements, build, deploy, bottle setup, launch.
- **[graphics-performance.md](graphics-performance.md)** — backends (D3DMetal / DXMT / DXVK) and the optional GPTK4 upgrade.
- **[troubleshooting.md](troubleshooting.md)** — common failures and fixes.

**To understand how it works:**
- **[technical.md](technical.md)** — the full architecture, Rosetta fixes, anti-cheat port, module swap.
- **[13 — Working solution](project-information/13-working-solution.md)** — the complete solution write-up.

**To go deeper:**
- **[project-information/README.md](project-information/README.md)** — index of the full engineering record.
- **[mod-injection/README.md](mod-injection/README.md)** — research on running EFMI/XXMI cosmetic mods.
- **[references.md](project-information/references.md)** — consolidated source list.

---

## Key facts quick reference

```text
Project:        Endfield_FineWine
Game:           Arknights: Endfield (Unity 2021.3.34f5, IL2CPP)
Platform:       Apple Silicon macOS (x86_64 Wine under Rosetta 2)
Foundation:     CrossOver 26.3 (Wine 11.0) + patches
Anti-cheat:     ACE (Anti-Cheat Expert) = rebranded TenProtect
Swapped modules: ntdll.so, kernel32.dll, ntoskrnl.exe  (only 3)
Recommended:    DXMT backend + -force-d3d11 + TAAU
Reference FPS:  ~120 FPS on Max settings (M4 Pro, 24 GB)
License:        tooling GPL-3.0-or-later; Wine patches LGPL-2.1-or-later
Website:        https://endfield-finewine.web.app
Releases:       https://github.com/stoicswe/Endfield_FineWine/releases
```html

---

## Credits

- **[dw-proton / Dawn Winery](https://dawn.wine/)** — the Linux ACE/Endfield patches this project ports.
- **[CodeWeavers CrossOver](https://www.codeweavers.com/crossover)** and the **[Wine](https://www.winehq.org/)** project — the foundation.
- **[Apple Game Porting Toolkit](https://developer.apple.com/games/game-porting-toolkit/)** — D3DMetal.
- **[Khronos Group MoltenVK](https://github.com/KhronosGroup/MoltenVK)** — Vulkan-on-Metal (Apache-2.0).
- **WineHQ Bug 45083** reporters — prior art that framed the Rosetta VMProtect problem.
