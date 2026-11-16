# Patch & Script Reference

This page is the complete reference for everything in `patches/` and `scripts/` — what each patch changes, what each script does, which environment variables they read, and how to run them. It is the companion to the narrative explanations in [Technical Architecture](technical.md) and the step-by-step [Installation & setup](installation.md).

If you only want to *use* FineWine, read [Installation](installation.md) instead. Come here when you need to know **which patch does what**, **which script to run for a given job**, or **what a script's flags and environment variables are**.

---

## Contents

| Section | Covers |
|---|---|
| [1. How the pieces fit together](#1-how-the-pieces-fit-together) | The build → patch → swap → bottle → launch pipeline |
| [2. Patch layout and conventions](#2-patch-layout-and-conventions) | Directory structure, naming, licensing |
| [3. x64 patches — stage 1 (macOS)](#3-x64-patches--stage-1-macos) | Rosetta 2 signal fixes and macOS-specific Wine changes |
| [4. x64 patches — stage 2 (dw-proton port)](#4-x64-patches--stage-2-dw-proton-port) | Anti-cheat patches ported from Linux |
| [5. x64 patches — `ace-core` series](#5-x64-patches--ace-core-series) | The late-2026 `ACE-CORE*.sys` driver work |
| [6. Graphics patches](#6-graphics-patches) | MoltenVK, DXMT, FEX |
| [7. ARM patches](#7-arm-patches) | CrossOver ARM (experimental) |
| [8. FineWine runtime patches](#8-finewine-runtime-patches) | The standalone runtime (`patches/runtime`) |
| [9. Build scripts](#9-build-scripts) | `build-wine.sh`, `build-wine-arm.sh`, `build-moltenvk.sh`, … |
| [10. Deploy scripts](#10-deploy-scripts) | `swap-into-crossover.sh`, `create-bottle.sh`, `apply-modules.sh` |
| [11. Launch and integration scripts](#11-launch-and-integration-scripts) | `launch-endfield.sh`, `notproton-register.sh` |
| [12. Diagnostics and capture](#12-diagnostics-and-capture) | `01-capture-failure.sh`, `diagnose-vulkan.sh` |
| [13. Runtime build and test scripts](#13-runtime-build-and-test-scripts) | `build-finewine-runtime.sh`, `test-finewine-runtime.sh`, … |
| [14. Helper libraries](#14-helper-libraries) | `scripts/lib/*` |
| [15. CI and wiki scripts](#15-ci-and-wiki-scripts) | `.github/scripts/*` |
| [16. Environment variable reference](#16-environment-variable-reference) | Every variable, in one table |
| [17. Troubleshooting the tooling](#17-troubleshooting-the-tooling) | When a script fails |

---

## 1. How the pieces fit together

FineWine does **not** ship a whole Wine. It builds a minimal 64-bit Wine, applies a patch series, and then **surgically swaps a handful of modules** into a copy of your licensed CrossOver. Everything else — graphics runtimes, fonts, TLS — stays CodeWeavers' own.

```mermaid
flowchart LR
    SRC["CrossOver 26.3 source<br/>(crossover-sources-26.3.0.tar.gz)"] --> FETCH["build-wine.sh fetch"]
    FETCH --> APPLY["build-wine.sh apply<br/>(patches/x64/stage1-macos + stage2-dwproton)"]
    APPLY --> BUILD["build-wine.sh build"]
    BUILD --> MODS["build/wine-build64<br/>ntdll.so · kernel32.dll · ntoskrnl.exe · …"]
    MODS --> SWAP["swap-into-crossover.sh"]
    CX["/Applications/CrossOver.app"] --> SWAP
    SWAP --> PATCHED["/Applications/CrossOver_Endfield_Patch.app"]
    PATCHED --> BOTTLE["create-bottle.sh"]
    BOTTLE --> LAUNCH["Gryphline launcher<br/>→ Launch with DirectX 11"]
```html

The three load-bearing modules are:

| Module | Installed to | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/` | The two Rosetta 2 signal fixes, `NtDelayExecution` QPC timing, the `lib64` rpath |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | The `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | The `ntoskrnl.exe` backports and ACE-CORE support |

Later releases added `lsass.exe`, `wineboot.exe`, `wineserver`, `rundll32.exe`, `wdfldr.sys` and `nsi.dll` — see [§10](#10-deploy-scripts) for the current module list.

---

## 2. Patch layout and conventions

```text
patches/
├── README.md                     ← inventory + licensing (read this first)
├── x64/
│   ├── stage1-macos/             ← our own macOS/Rosetta fixes
│   ├── stage2-dwproton/          ← ported from dw-proton (Dawn Winery)
│   │   ├── misc/                 ← int3 hack, QPC timing, wdfldr stubs
│   │   ├── em-backports/         ← ntoskrnl.exe implementations
│   │   └── ace-core/             ← ACE-CORE*.sys support (0001–0019)
│   └── moltenvk/                 ← patched MoltenVK for the x64 payload
├── ARM/
│   ├── stage1-macos/             ← ARM equivalents (0010–0014)
│   └── winemac-shim/             ← fwalpha.m runtime library
├── runtime/                      ← FineWine's own runtime (0001–0025)
├── fex/                          ← FEX x18 fix
├── dxmt/                         ← DXGI passthrough, NGX, MetalFX
└── moltenvk/                     ← ray tracing, DLSS-as-MetalFX
```python

### Naming

- Patches are numbered `NNNN-short-description.patch` and are applied **in numeric order** within a directory.
- The number is part of the *apply order*, not a stable ID. When a patch is rebased or renumbered, the description stays the same.
- `stage1-macos` and `stage2-dwproton` are applied as two separate series; `ace-core` is applied between `misc` and `stage1-macos` by `build-wine.sh`.

### Licensing — important

| Path | License | Why |
|---|---|---|
| `patches/x64/stage1-macos/`, `patches/ARM/`, `patches/runtime/`, `patches/fex/`, `patches/dxmt/`, `patches/moltenvk/` | **GPL-3.0-or-later** (project tooling) | Original work |
| `patches/x64/stage2-dwproton/` | **LGPL-2.1-or-later** | Modifications to Wine; retain upstream authors' rights |
| `patches/x64/moltenvk/` | **Apache-2.0** | MoltenVK's license |

The `stage2-dwproton/` patches originate from the [dw-proton (Dawn Winery)](https://dawn.wine/) project. They cannot be relicensed by this project. See [`patches/README.md`](../patches/README.md) for the full provenance table.

> [!NOTE]
> Do **not** upstream Endfield-specific work to dw-proton. Their `AGENTS.md` is explicit that anti-cheat research belongs to the other project.

---

## 3. x64 patches — stage 1 (macOS)

These are the fixes that make CrossOver-on-Apple-Silicon behave like Linux Wine for protected games. They live in `patches/x64/stage1-macos/` and are the project's original contribution.

### 3.1 The two Rosetta 2 signal fixes

Both are in `dlls/ntdll/unix/signal_x86_64.c`, in the `segv_handler` / `TRAP_x86_PRIVINFLT` path, alongside CrossOver's existing `handle_cet_nop` and `emulate_xgetbv` hacks.

| Fix | Problem | Change |
|---|---|---|
| **`0F 1F` NOP skip** | VMProtect emits multi-byte `0F 1F` NOPs by the hundred-thousand. Rosetta 2 raises `EXC_BAD_INSTRUCTION` on some forms; Wine turned that into `EXCEPTION_ILLEGAL_INSTRUCTION`, and the protector's SEH handler looped ("coll
