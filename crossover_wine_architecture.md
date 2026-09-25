# CrossOver Wine Architecture on Apple Silicon

> **Section:** Engineering Reference  
> **Page:** `crossover_wine_architecture`  
> **Scope:** How CrossOver's Wine runs on Apple Silicon, the `win32on64` mechanism, Rosetta 2 translation, bundle layout, and the architectural constraints that shaped this project's fixes.

---

## 1. What CrossOver Is

CrossOver (CodeWeavers) is a commercial Wine distribution. Its Wine is a **fork of upstream Wine** with CodeWeavers-specific patches, still governed by **LGPL-2.1** for the Wine portions (`COPYING.LIB`) — which is why the source must be published and can be legally modified and rebuilt.

- **Source tarballs:** <https://media.codeweavers.com/pub/crossover/source/> (directory listing returns HTTP 403 to automated fetchers; use a browser).
- **Git mirror:** `github.com/tbodt/crossover-wine` (LGPL-2.1).
- **Active community build fork:** `Gcenx/winecx` (branch `crossover-wine`).

CrossOver bundles proprietary additions on top of Wine: a custom GUI driver (`winemac.drv`), graphics backends (D3DMetal, DXMT, DXVK+MoltenVK), a Mach-based synchronization system (MSync), and a bottle management framework. These are **not** part of upstream Wine and are not covered by the LGPL source-availability requirement.

---

## 2. The `win32on64` Architecture

### 2.1 Why It Exists

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic Windows WoW64 therefore cannot run on modern macOS. CrossOver's answer is **`win32on64`**: a mechanism that runs 32-bit x86 Windows code **inside a single 64-bit macOS process**.

### 2.2 How It Works

```json
┌─────────────────────────────────────────────────────┐
│              64-bit macOS Process                     │
│                                                     │
│  ┌───────────────────────────────────────────────┐  │
│  │  Wine x86_64 (the 64-bit side)                │  │
│  │  • Handles all 64-bit Windows API calls       │  │
│  │  • Manages memory, threads, files             │  │
│  │  • Loads 64-bit PE modules                    │  │
│  └──────────────────┬────────────────────────────┘  │
│                     │                               │
│  ┌──────────────────▼────────────────────────────┐  │
│  │  win32on64 thunk layer                        │  │
│  │  • i386 LDT (Local Descriptor Table)          │  │
│  │  • Custom Clang/LLVM thunk code               │  │
│  │  • Marshals calls across 32/64-bit boundary   │  │
│  └──────────────────┬────────────────────────────┘  │
│                     │                               │
│  ┌──────────────────▼────────────────────────────┐  │
│  │  32-bit guest Windows code                    │  │
│  │  • 32-bit PE modules (winex11.drv, etc.)      │  │
│  │  • Runs as x86 instructions in the LDT        │  │
│  └───────────────────────────────────────────────┘  │
│                                                     │
│  macOS Kernel (arm64 on Apple Silicon)              │
│  Rosetta 2 translates x86_64 → arm64               │
└─────────────────────────────────────────────────────┘
```yaml

Key technical details:

- **i386 LDT mechanism:** CrossOver uses the `i386_set_ldt()` syscall to set up a local descriptor table that allows 32-bit code segments to execute inside a 64-bit process. On macOS 10.15.0–10.15.3, **SIP had to be disabled** for this to work; 10.15.4 added an entitlement removing that need.
- **Custom Clang/LLVM:** Stock upstream LLVM/Clang **cannot** build `--enable-win32on64`. CodeWeavers modifies the compiler to emit **thunk code** that marshals calls across the 32/64-bit boundary. This is why `win32on64` is architecturally different from Microsoft's or upstream Wine's WoW64 — it is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.
- **Enabled with:** `./configure --enable-win32on64`. Resulting loader binaries are named **`wine32on64`** (and `wine32on64-preloader`).
- **16-bit executables:** Not supported.
- **All Wine support code and macOS dependencies:** Stay 64-bit. Only guest Windows code runs 32-bit.

### 2.3 `win32on64` vs. Classic WoW64

| Aspect | CrossOver `win32on64` | Microsoft / Wine WoW64 |
|---|---|---|
| Mechanism | i386 LDT + custom Clang thunks | Native hardware support for 32-bit mode |
| Compiler | CodeWeavers-patched Clang/LLVM | Stock compiler |
| Portability | macOS-only | Cross-platform |
| Merged upstream? | **No** | Yes (Wine) |
| 32-bit process | Single 64-bit process | Separate 32-bit process |

---

## 3. Apple Silicon: x86_64 Under Rosetta 2

### 3.1 The Translation Stack

On Apple Silicon, CrossOver Wine is an **x86_64 build**. The entire 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64) at runtime. The `win32on64` 32-bit guest code sits on top of that.

```json
Windows API calls
       │
       ▼
Wine (x86_64) ──── Rosetta 2 (x86_64 → arm64) ──── arm64 CPU
       │
       ├── Graphics:  D3DMetal / DXMT / DXVK+MoltenVK → Metal
       ├── Sync:      MSync (kqueue / Mach semaphores)
       └── Audio:     CoreAudio via wine_midi / wineaudio
```python

⚠️ **Important nuance:** Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon. Running 32-bit code under Rosetta was a fragile custom hack, not routine translation. This is precisely why CrossOver is dropping `win32on64` and 32-bit bottles.

### 3.2 Rosetta 2's Fingerprint Surface

Rosetta 2 introduces detection surface that doesn't exist on Linux:

- **CPUID brand string:** Reports `GenuineIntel`, Family 6 — but the brand string contains `VirtualApple` (readable via CPUID leaves `0x80000002`–`0x80000004`). This is the **strongest Rosetta tell** an x86 process can self-detect.
- **AVX/AVX2/AVX-512:** macOS 15 (Sequoia) added AVX and AVX2 support under Rosetta, but **AVX-512 remains unsupported**. A binary probing for AVX-512 can detect translation or crash with SIGILL.
- **`sysctl.proc_translated == 1`:** A macOS syscall that indicates the process is running under translation — but this is only reachable by macOS-native code, not by ACE's Windows-side code through Wine.
- **Memory ordering:** Apple TSO mode differs from x86's native ordering, theoretically usable for side-channel detection, though no evidence exists that ACE exploits this.

### 3.3 The `ROSETTA_ADVERTISE_AVX` Flag

CrossOver's `bin/wine` wrapper automatically sets `ROSETTA_ADVERTISE_AVX=1` (unless explicitly set to `0`), which tells the translated process that AVX/AVX2 are available. This matters for games that probe CPU capabilities. No `cxbottle.conf` key is needed — it's handled by the wrapper.

---

## 4. Bundle Layout — The Files You Edit

Understanding the bundle layout is essential for any modification to CrossOver's Wine:

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                      ← CX_ROOT (exposed at runtime)
            ├── bin/                         ← Added to PATH by CrossOver
            │   ├── wine                     wineloader
            │   ├── wine64
            │   ├── wine64-preloader         (and/or wine32on64 / wine32on64-preloader)
            │   ├── wineserver               (per-prefix daemon, 64-bit macOS process)
            │   └── wineloader
            ├── lib/wine/                    ← 32-bit-side PE + .so libraries
            ├── lib64/wine/                  ← 64-bit-side PE + .so libraries
            │   └── apple_gpt/               ← GPTK / D3DMetal payload
            ├── lib64/libMoltenVK.dylib
            └── etc/CrossOver.conf           ← [Bottle Defaults]/[EnvironmentVariables]
```bash

### Runtime Environment Variables

CrossOver sets these at runtime (confirmed from CodeWeavers forum output):

```bash
CX_ROOT      = /Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH        += .../SharedSupport/CrossOver/bin
WINESERVER   = .../bin/wineserver
WINELOADER   = .../bin/wineloader
DYLD_LIBRARY_PATH = .../lib64
```html

### Bottle Structure

Bottles (Wine prefixes) live at `~/Library/Application Support/CrossOver/Bottles/<name>/`:

```yaml
<Bottle>/
├── cxbottle.conf          ← Backend settings, environment variables
├── *.reg                  ← Registry files
├── drive_c/               ← C: drive emulation
├── dosdevices/            ← Drive mappings
├── cxassoc.conf           ← File association config
├── cxmenu.conf            ← Start menu entries
├── cxnsplugin.conf        ← Netscape plugin config
├── desktopdata/           ← Desktop integration
└── windata/               ← Windows data
```yaml

The `cxbottle.conf` file is the central configuration point. CrossOver's GUI stores all graphics backend settings in the bottle's `[EnvironmentVariables]` section:

| GUI Setting | `cxbottle.conf` Key | Values |
|---|---|---|
| Graphics Backend | `CX_GRAPHICS_BACKEND` | `d3dmetal`, `dxmt`, `dxvk`, `wined3d`; absent = **Auto** |
| DLSS (D3DMetal) | `D3DM_ENABLE_METALFX` | `1` |
| DLSS (DXMT) | `DXMT_ENABLE_NVEXT` | `1` |
| MSync | `WINEMSYNC` | `1` |

---

## 5. How CrossOver Differs from Proton

This divergence is critical because most of the anti-cheat research and patches originate from the Linux/Proton ecosystem:

| Aspect | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| **32-on-64** | `win32on64` + custom Clang thunks | Classic multilib / WoW64 |
| **GUI driver** | Mature `winemac.drv` (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **Synchronization** | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| **App hacks** | CrossOver-specific | Proton/dw-proton-specific |
| **Compiler** | CodeWeavers' bundled Clang/LLVM | Stock GCC/Clang |
| **Source base** | CrossOver Wine fork (`winecx`) | Valve's Proton fork (Wine upstream) |

**Why this matters for patching:** dw-proton patches were written against Proton's Wine tree. They **cannot be assumed to apply cleanly** to CrossOver's `winecx` + `win32on64` fork. Rebase conflicts are expected, and the `win32on64` module.c in particular may have diverged significantly from upstream Wine's.

---

## 6. The Arm64 Transition — A Strategic Risk

### 6.1 Current Direction

CodeWeavers has announced **native arm64 CrossOver** builds:

- **Linux preview** since November 2025 (FEX + ARM64EC + LLVM 21, no Rosetta).
- **Mac in progress** — intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**.
- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**.

### 6.2 Impact on This Project

The dw-proton int3 hack that makes Endfield launch is `#ifdef __x86_64__` — it exists **only in an x86_64 Wine**. The platform is trending toward native arm64 exactly where that fix would vanish:

| Patch | x86_64-under-Rosetta CrossOver | native arm64 CrossOver |
|---|---|---|
| int3 hack (`#ifdef __x86_64__`) | ✅ Compiles | ❌ Compiles out entirely |
| `NtDelayExecution` QPC | ✅ Portable | ✅ Portable |
| em-backports (all 18) | ✅ Portable C | ✅ Portable C |
| wdfldr / misc | ✅ Portable | ✅ Portable |

**Bottom line:** The project must target an **x86_64 CrossOver base under Rosetta 2** — the only configuration where the load-bearing int3 dispatcher spoof exists. This is compatible with today's DIY FOSS build but collides with CrossOver's native-arm64 direction. Pin to an x86_64 CrossOver base for now
