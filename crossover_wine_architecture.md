# CrossOver Wine Architecture

> **Engineering Reference** — Deep dive into how CrossOver's Wine is built, packaged, and integrated on Apple Silicon macOS, and how Endfield_FineWine surgically modifies it.

---

## Table of Contents

1. [What CrossOver's Wine Is](#what-crossovers-wine-is)
2. [The `win32on64` Architecture](#the-win32on64-architecture)
3. [Apple Silicon: x86_64 Under Rosetta 2](#apple-silicon-x86_64-under-rosetta-2)
4. [The arm64 Transition (Strategic Risk)](#the-arm64-transition-strategic-risk)
5. [Bundle Layout — The Files We Edit](#bundle-layout--the-files-we-edit)
6. [CrossOver Wine vs. Proton Wine](#crossover-wine-vs-proton-wine)
7. [Graphics Integration](#graphics-integration)
8. [Sync Mechanisms: MSync](#sync-mechanisms-msync)
9. [The Surgical Module Swap](#the-surgical-module-swap)
10. [Building CrossOver's Wine from Source](#building-crossovers-wine-from-source)

---

## What CrossOver's Wine Is

CrossOver (CodeWeavers) is a commercial Wine distribution. Its Wine is a **fork of upstream Wine** with CodeWeavers-specific patches, still governed by **LGPL-2.1** for the Wine portions (`COPYING.LIB`) — which is why the source must be published.

| Property | Detail |
|---|---|
| License | LGPL-2.1 (Wine portions) |
| Source | [codeweavers.com/crossover/source](https://www.codeweavers.com/crossover/source) |
| Git mirror | [`tbodt/crossover-wine`](https://github.com/tbodt/crossover-wine) |
| Active community fork | [`Gcenx/winecx`](https://github.com/Gcenx/winecx) (branch `crossover-wine`) |
| Current base (CrossOver 26.3) | Wine **11.0** |
| Current base (CrossOver 27) | Wine 11.x with NTSync |

> **Key fact:** CrossOver's Wine is **not** a vanilla upstream Wine build. It carries CodeWeavers' `win32on64` innovation, custom graphics backends (D3DMetal, DXMT), and Mach-based synchronization (MSync). This divergence is why dw-proton patches **cannot be assumed to apply cleanly** — they were written against Proton's Wine.

---

## The `win32on64` Architecture

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run. CrossOver's answer is **`win32on64`**:

### How It Works

```json
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ 32-bit guest code: win32on64 (i386 LDT segment inside 64-bit process)
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```json

### Key Characteristics

- **Runs 32-bit x86 Windows code inside a single 64-bit macOS process.** All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit.
- **Relies on the i386 LDT** (local descriptor table) / `i386_set_ldt` — a Catalina-era kernel feature allowing a 32-bit code segment inside a 64-bit process.
- **On macOS 10.15.0–10.15.3, SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need.
- **Requires a custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.**
- Enabled with: `./configure --enable-win32on64`
- Resulting loader binaries are named `wine32on64` (and `wine32on64-preloader`).

> ⚠️ **Architecturally different from Microsoft/Wine WoW64:** `win32on64` is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

### The Endfield Relevance

**Arknights: Endfield is 64-bit only** — `Endfield.exe` loads at `0x140000000`, `EndfieldBase.dll` and all game DLLs at 64-bit addresses. `win32on64`/`cx-llvm` exist only to run **32-bit** guest code. A **64-bit-only Wine** builds with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), sidestepping the (now-unavailable) patched CrossOver clang.

This is the recommended build path for Endfield_FineWine.

---

## Apple Silicon: x86_64 Under Rosetta 2

**On Apple Silicon, CrossOver Wine is an x86_64 build.** The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64).

### Why This Matters for the dw-proton Patches

The dw-proton `int3` hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The DIY FOSS build path (`#!/usr/bin/env arch -x86_64 bash`) produces exactly this configuration, so the hack *will* compile in.

```python
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     └─ #ifdef __x86_64__ int3 hack COMPILES IN ✅
```python

### Rosetta 2 Detection Surface

Rosetta 2 reports CPUID **vendor = `GenuineIntel`, Family 6**, so a naive vendor check passes. But there are concrete tells:

| Tell | Detail |
|---|---|
| **CPUID brand string** | Contains `VirtualApple` (CPUID leaves `0x80000002`–`0x80000004`) |
| **AVX / AVX2** | Supported under macOS 15+ (Sequoia) |
| **AVX-512** | **Still unsupported** — residual SIGILL on some AVX2 binaries |
| **Memory ordering** | Apple TSO mode (theoretically usable, no evidence ACE uses it) |

> **Note:** The `sysctl.proc_translated == 1` form is a **macOS syscall** that ACE's Windows-side code can't reach through Wine — it matters to CrossOver's own tooling, not to ACE.

---

## The arm64 Transition (Strategic Risk)

CodeWeavers has announced **native arm64 CrossOver** builds:

- **Linux preview** since Nov 2025
- **Mac in progress** — intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**
- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**

### Why This Is a Risk for Endfield_FineWine

| Patch | x86_64-under-Rosetta CrossOver | native arm64 CrossOver |
|---|---|---|
| int3 hack (`misc/0002`/`0003`) | ✅ **compiles** (`#ifdef __x86_64__` satisfied) | ❌ **compiles out entirely** — `asm("int3")` is meaningless on ARM |
| `NtDelayExecution` QPC (`misc/0004`) | ✅ portable | ✅ portable |
| em-backports (all 18) | ✅ portable C | ✅ portable C |

**Bottom line:** Target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists. A native arm64 port keeps the em-backports and the QPC fix but **loses the int3 spoof**, which may be essential for ACE.

---

## Bundle Layout — The Files We Edit

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT (exposed at runtime)
            ├── bin/                         ← added to PATH by CrossOver
            │   ├── wine                     wineloader
            │   ├── wine64
            │   ├── wine64-preloader
            │   ├── wineserver               (per-prefix daemon, 64-bit macOS process)
            │   └── wineloader
            ├── lib/wine/                    ← 32-bit-side PE + .so libraries
            ├── lib64/wine/                  ← 64-bit-side PE + .so libraries
            │   └── apple_gpt/               ← GPTK / D3DMetal payload
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables]
```bash

### Runtime Environment

```bash
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

### Bottles (Prefixes)

Bottles live at `~/Library/Application Support/CrossOver/Bottles/<name>/` — each with `cxbottle.conf`, `*.reg`, `drive_c`, `dosdevices`, etc.

### The Three Swapped Modules

Endfield_FineWine builds a **minimal 64-bit-only Wine** and swaps **only three core modules** into a copy of `CrossOver.app`:

| Module | Location in CrossOver | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes (`0F 1F` NOP-skip + privileged-instruction `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION`), `NtDelayExecution` QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof (tpshell workaround) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 `ntoskrnl.exe` em-backports for ACE's kernel driver |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

---

## CrossOver Wine vs. Proton Wine

| | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

This divergence is why dw-proton patches **cannot be assumed to apply cleanly** to CrossOver's tree — they were written against Proton's Wine.

---

## Graphics Integration

CrossOver 26 bundles **D3DMetal 3.0** (= GPTK 3.0), which translates **Direct3D 11 and 12 directly to Metal** (skipping the DXVK→MoltenVK hops).

### The Four D3D11 Implementations Inside CrossOver 26.x

| # | `d3d11.dll` | Size | What it is |
|---|---|---|---|
| 1 | `lib/wine/x86_64-windows/d3d11.dll` | 425 552 B | Wine **wined3d** D3D11 (the "stock" one) |
| 2 | `lib64/apple_gptk/wine/x86_64-windows/d3d11.dll` | 114 240 B | **D3DMetal / GPTK shim** — thin forwarder into `D3DMetal.framework` |
| 3 | `lib/dxmt/x86_64-windows/d3d11.dll` | 4 772 768 B | **DXMT** — full native D3D11→Metal implementation |
| 4 | `lib/dxvk/x86_64-windows/d3d11.dll` | 3 165 760 B | **DXVK** — full native D3D11→Vulkan implementation |

### Backend Selection

`lib/wine/x86_64-unix/cxcompatdb.so` is the per-process backend selector. It reads the bottle's `CX_GRAPHICS_BACKEND` setting and applies the backend per process.

**The bottle's `system32/d3d11.dll` is NOT rewritten** — the backend is applied by redirecting the *load*, not by copying files into the prefix.

### `cxbottle.conf` Keys

| GUI Setting | Key | Values |
|---|---|---|
| Graphics | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; key absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

### Graphics Stack (CrossOver 26)

```text
Wine 11.0 · Wine Mono 10.4.1 · vkd3d 1.18 (D3D12→Vulkan) · DXMT v0.72 · D3DMetal 3.0
```yaml

---

## Sync Mechanisms: MSync

**MSync** (Mach-semaphore synchronization) is CrossOver's alternative to Linux's esync/fsync. It uses **kqueue / Mach semaphores** for inter-process synchronization.

- Enabled via `WINEMSYNC=1` in the bottle's `cxbottle.conf`
- Already configured by `scripts/create-bottle.sh` for the `Arknights Endfield` bottle
- On Apple Silicon, MSync is **recommended** for gameplay performance

> **Note:** The Gryphline launcher crash (`QtWebEngineProcess.exe` → `0xe0000008`) is **unrelated** to MSync — it persists with MSync off.

---

## The Surgical Module Swap

Instead of compiling and replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), Endfield_FineWine builds a **minimal 64-bit-only Wine** and swaps **only three core modules**:

### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends. `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through
