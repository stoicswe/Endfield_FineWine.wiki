# CrossOver Wine Architecture

> **Audience:** Engineers, contributors, and advanced users who want to understand *how* the FineWine patches physically integrate with CodeWeavers CrossOver on Apple Silicon. If you just want to get the game running, start with the [Installation guide](../installation) instead.
>
> **Scope:** This page documents the structure of CrossOver's Wine on macOS, the execution model under Rosetta 2, the bundle layout, and the surgical module-swap technique that FineWine uses to deliver its anti-cheat fixes without rebuilding or redistributing the entire application.

---

## Overview

FineWine does **not** ship a full Wine build. Instead, it builds a *minimal* 64-bit-only Wine carrying a small set of patches, then swaps **three core modules** into a copy of CrossOver. Everything else — graphics runtimes, fonts, TLS, window management, audio — stays as stock CodeWeavers binaries.

Understanding this architecture matters because it explains:

- Why only certain files change (and why touching others breaks the game).
- Why the patched `ntdll.so` needs a special `LC_RPATH` fix to reach D3DMetal.
- Why the build must target a specific CrossOver/Wine version (ABI matching).
- Why the anti-cheat fixes are tied to an **x86_64** Wine running under Rosetta 2.

For the full narrative of how these fixes were discovered, see [Technical Architecture & Under the Hood](../technical).

---

## What CrossOver Is

CrossOver is CodeWeavers' commercial Wine distribution. Its Wine is a **fork of upstream Wine** with CodeWeavers patches, and the Wine portions remain governed by **LGPL-2.1** (`COPYING.LIB`) — which is why the source must be published and why FineWine's patches to those files also remain LGPL.

| Resource | Location |
|---|---|
| Source tarballs | `https://media.codeweavers.com/pub/crossover/source/crossover-sources-<VERSION>.tar.gz` |
| Source landing page | [codeweavers.com/crossover/source](https://www.codeweavers.com/crossover/source) (returns HTTP 403 to automated fetchers — use a browser) |
| Community build fork | [`Gcenx/winecx`](https://github.com/Gcenx/winecx) (branch `crossover-wine`) |
| Git mirror | [`tbodt/crossover-wine`](https://github.com/tbodt/crossover-wine) |

> [!IMPORTANT]
> **Version pinning is mandatory.** FineWine's swapped modules are compiled against a specific CrossOver release's Wine ABI. The reference build targets **CrossOver 26.3** (Wine 11.0). Swapping modules built for one version into a CrossOver of a different version can crash or silently misbehave because internal structures and wineserver request numbers differ. See [CrossOver ARM on Wine 11.21](../project-information/19-arm-wine-11.21) for a concrete case where a Wine point release renumbered wineserver requests.

---

## The macOS Execution Model

### `win32on64` — running 32-bit code in a 64-bit world

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — there is no 32-bit `dyld` and no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run.

CrossOver's answer is **`win32on64`**, which runs 32-bit x86 Windows code **inside a single 64-bit macOS process**:

- It relies on a Catalina-era kernel feature that allows a 32-bit code segment inside a 64-bit process, set up via the **i386 LDT** (`i386_set_ldt`).
- On macOS 10.15.0–10.15.3, SIP had to be disabled for `wine32on64` to change LDT state; 10.15.4 added an entitlement that removed that requirement.
- All of Wine's own support code and every macOS dependency library stay 64-bit; only guest Windows code runs 32-bit. 16-bit executables are unsupported.
- It requires a **custom-patched Clang/LLVM** that emits thunk code to marshal calls across the 32/64-bit boundary. Stock upstream LLVM/Clang cannot build `--enable-win32on64`.
- It is enabled with `./configure --enable-win32on64`, producing loader binaries named `wine32on64`.

This is architecturally different from Microsoft/Wine WoW64 and is macOS-specific, which is why upstream Wine never merged it.

> [!NOTE]
> **FineWine sidesteps `win32on64` entirely.** Arknights: Endfield is a 64-bit-only title (`Endfield.exe` loads at `0x140000000`). FineWine builds a **64-bit-only Wine** with the standard toolchain, avoiding the (now-unavailable) patched CrossOver clang. See [Building CrossOver Wine from Source](../project-information/04-building-crossover-wine).

### Apple Silicon: it's x86_64 under Rosetta 2

On Apple Silicon, CrossOver's Wine is an **x86_64 build**. The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64):

```python
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```python

This is the single most important architectural fact for FineWine. The load-bearing anti-cheat fix — the `KiUser*Dispatcher` int3 spoof — is guarded by `#ifdef __x86_64__`. It only compiles into an x86_64 Wine. A native arm64 CrossOver would omit it entirely.

> [!IMPORTANT]
> **The DIY build produces x86_64 (Intel) Wine binaries that run under Rosetta 2 — it is NOT a native arm64 Wine.** This is deliberate: it is the only configuration where the `#ifdef __x86_64__` int3 hack compiles in. See [dw-proton ACE patches](../project-information/02-dwproton-ace-patches) for the arch-fragility analysis.

---

## Bundle Layout

These are the files inside a CrossOver app bundle that FineWine's tooling reads and edits.

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT (exposed at runtime)
            ├── bin/                         ← added to PATH by CrossOver
            │   ├── wine                     wineloader
            │   ├── wine64
            │   ├── wine64-preloader         (and/or wine32on64 / wine32on64-preloader)
            │   ├── wineserver               (per-prefix daemon, 64-bit macOS process)
            │   └── wineloader
            ├── lib/wine/                    ← 32-bit-side PE + .so libraries (incl. dxvk)
            ├── lib64/wine/                  ← 64-bit-side PE + .so libraries (incl. dxvk)
            │   └── apple_gpt/               ← GPTK / D3DMetal payload (CXPatcher's EXTERNAL_RESOURCES_ROOT)
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables], CX_BOTTLE_PATH
```text

The runtime environment CrossOver sets up (confirmed from CodeWeavers forum output):

```html
CX_ROOT           = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH             += .../SharedSupport/CrossOver/bin
WINESERVER        = .../bin/wineserver
WINELOADER        = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

**Bottles** (Wine prefixes) live at `~/Library/Application Support/CrossOver/Bottles/<name>/`, each with its own `cxbottle.conf`, `*.reg`, `drive_c`, and `dosdevices`.

> [!TIP]
> The `apple_gpt/` payload (with a trailing **k**) is Apple's Game Porting Toolkit / D3DMetal. It is a separate graphics concern from the anti-cheat module swap. See [Graphics & Performance](../graphics-performance) for how GPTK4 is installed and why it is optional for the DXMT path.

---

## The Surgical Module Swap

Rather than compile and replace the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), FineWine builds a minimal 64-bit-only Wine and swaps **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal-handling fixes, `0F 1F` NOP skip, privileged-instruction classification, `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (tpshell workaround) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions ACE's driver calls |

All other libraries — graphics, audio, window management, fonts, TLS — remain stock CodeWeavers binaries.

> [!NOTE]
> Later ACE-CORE work expanded this set. The late-2026 `ACE-CORE*.sys` regression added an `ace-core/` patch series and now ships additional modules including `lsass.exe` (a new file, absent from stock CrossOver) and a patched `wineboot.exe`. See [The ACE-CORE regression](../project-information/14-ace-core-regression).

### Why only three modules?

The minimal build carries no bundled fonts, TLS, or graphics libraries. That is fine because the swap only replaces the three modules that carry FineWine's behavioral changes; CrossOver already provides everything else. This keeps the payload small, the licensing story clean (only LGPL Wine files change), and the risk surface minimal.

### The swap procedure (manual reference)

The scripted path (`scripts/swap-into-crossover.sh`) automates this, but the manual equivalent is instructive:

```bash

# Copy CrossOver (must be 26.3) so the original stays intact

APP="/Applications/CrossOver_End
