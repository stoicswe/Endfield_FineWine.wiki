# CrossOver Wine Architecture on macOS

> **Engineering Reference** — Understanding the Wine build target, the `win32on64` translation layer, Rosetta 2 interaction, and the bundle layout that all patches and deployment scripts assume.

## Overview

CrossOver on Apple Silicon is **not** a native arm64 Wine. It is an **x86_64 Wine build translated by Rosetta 2**, with a special `win32on64` subsystem for 32-bit Windows guests. Every patch in this project, every script in `scripts/`, and the `swap-into-crossover.sh` deployment target this specific architecture. Understanding *why* this matters is essential before attempting any build or modification.

**Key architectural fact:** The dw-proton int3 hack (the load-bearing ACE bypass) is guarded by `#ifdef __x86_64__`. It **only compiles** into an x86_64 Wine tree. A future native arm64 CrossOver would compile it out entirely. This project pins to an x86_64 CrossOver base (26.2) specifically to keep that hack alive.

---

## 1. The Three-Layer Translation Stack

```json
Windows API calls
       ↓
Wine (x86_64 Mach-O)          ← dlls/*.so, dlls/*/*.dll
       ↓  Rosetta 2
arm64 Mach-O                   ← macOS kernel + frameworks
       ↓  Metal
Apple GPU
```text

### Layer 1: Wine (x86_64)

- CrossOver's fork of upstream Wine, patched for macOS (`winemac.drv`, MSync, etc.)
- Built as a single x86_64 binary tree (no arm64 components in the current generation)
- The `wine64` binary is the loader; `wineserver` is the per-prefix daemon

### Layer 2: Rosetta 2

- Apple's x86_64 → arm64 dynamic translator
- Reports CPUID as `GenuineIntel`, Family 6 — but leaves fingerprints (`VirtualApple` brand string, missing AVX-512)
- **Critical for this project:** Rosetta synthesizes `ERROR_sig` (x86 page-fault error byte) for execute faults — a macOS/Linux divergence that affects VMProtect-protected games

### Layer 3: Graphics & Sync

- **D3DMetal** (Apple GPTK): DirectX → Metal translation
- **DXMT**: D3D11 → Metal via `airconv` shader transpiler
- **DXVK + MoltenVK**: DirectX/Vulkan → Vulkan → Metal (two-hop)
- **MSync**: Mach semaphore-based synchronization (replaces Linux futex/esync)

---

## 2. The `win32on64` Subsystem

### Why it exists

Apple removed 32-bit support in macOS 10.15 Catalina. Classic Wine WoW64 (32-bit helper processes) cannot work. CrossOver's solution: run 32-bit Windows code **inside the same 64-bit process** using the i386 LDT (Local Descriptor Table).

### Technical requirements

- **Custom-patched Clang/LLVM** (`cx-llvm`): Stock LLVM cannot emit the thunk code needed to marshal calls across the 32/64-bit boundary
- **i386 LDT entries**: Set up via `i386_set_ldt` syscall (required SIP disable in 10.15.0–10.15.3; entitlement-based in 10.15.4+)
- **wine32on64 loader**: Named `wine32on64` (and `wine32on64-preloader`)

### Current status for this project

Endfield is **64-bit only** (`Endfield.exe` loads at `0x140000000`). Therefore:
- We build **64-bit-only Wine** (`--enable-win64`)
- We do **not** need `win32on64` or `cx-llvm`
- This sidesteps the unavailable `cx-llvm` bottle (GabLeRoux issue #51)

> ⚠️ **Verification needed:** Confirm CrossOver 26.2's source still supports 64-bit-only builds without the custom compiler. See [04-building-crossover-wine.md](04-building-crossover-wine.md).

---

## 3. Bundle Layout — The Files You Will Edit

```text
/Applications/CrossOver.app/
└── Contents/
    └── SharedSupport/
        └── CrossOver/                    ← CX_ROOT
            ├── bin/                       # Executables (added to PATH)
            │   ├── wine                   # Perl wrapper → sets WINEDEBUG, CX_LOG
            │   ├── wine64                 # 64-bit loader
            │   ├── wine64-preloader
            │   ├── wineserver             # Per-prefix daemon (Mach-O x86_64)
            │   └── wineloader
            ├── lib/wine/                  # 32-bit PE + .so libraries
            ├── lib64/wine/                # 64-bit PE + .so libraries
            │   └── apple_gpt/             # GPTK/D3DMetal payload (CXPatcher target)
            ├── lib64/libMoltenVK.dylib
            ├── lib/gnutls.30.dylib        # cxcompatdb dependency (rpath fix!)
            └── etc/CrossOver.conf        # Bottle defaults, env vars
```text

### Critical paths for patching

| Path | Purpose | Patched? |
|---|---|---|
| `lib64/wine/x86_64-unix/ntdll.so` | Signal handling, NOP skip, privileged instr | ✅ Stage 1 fixes |
| `lib64/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof | ✅ Stage 1 |
| `lib64/wine/x86_64-windows/ntoskrnl.exe` | 17 em-backports for ACE driver | ✅ Stage 2 |
| `lib64/apple_gpt/external/` | D3DMetal.framework + libd3dshared.dylib | Optional GPTK4 |

### Runtime environment variables (set by CrossOver wrapper)

```bash
CX_ROOT=/Applications/CrossOver.app/Contents/SharedSupport/CrossOver
PATH+=:$CX_ROOT/bin
WINESERVER=$CX_ROOT/bin/wineserver
WINELOADER=$CX_ROOT/bin/wineloader
DYLD_LIBRARY_PATH=$CX_ROOT/lib64
```bash

---

## 4. Code Signing & SIP Constraints

### SIP does NOT protect CrossOver

SIP filesystem protection in `/Applications` covers only Apple's preinstalled apps (Safari, Terminal, Console, App Store). CrossOver is user-installed and freely modifiable.

### The real barrier: bundle seal

macOS validates the code signature of `.app` bundles. When you swap binaries:
1. `Contents/CodeResources` and `Contents/_CodeSignature` become stale
2. macOS flags the bundle as "damaged"
3. **Every binary inside is SIGKILLed** (exit 137) — even unmodified ones

### The verified re-seal recipe (2026-09)

```bash

# On a fresh copy that has never been launched:

xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app
codesign --verify --deep --strict CrossOver_Endfield_Patch.app  # must pass
```html

**Why this works:** Nested binaries (bin/wineloader, bin/wineserver) keep CodeWeavers' Developer ID signatures. Only the outer bundle seal is replaced with an ad-hoc signature. The swapped PE modules (`kernel32.dll`, `ntoskrnl.exe`) need no individual signatures — the bundle seal covers them.

> ⚠️ **Provenance xattr trap:** If the copy was ever launched before re-sealing, macOS attaches `com.apple.provenance`. With this xattr present, signature-stripping alone fails — every binary gets SIGKILLed. Always re-seal with `--preserve-metadata=entitlements` on a fresh copy.

---

## 5. The arm64 Transition (Strategic Risk)

### Current trajectory

- **CrossOver 27**: Retires `win32on64` / 32-bit bottles, drops Intel Mac support, requires Apple Silicon + macOS 14+
- **Native arm64 builds**: In progress (FEX + ARM64EC + LLVM 21), no Rosetta dependency
- **Timeline**: Apple removing Rosetta expected ~macOS 28 (2027)

### Impact on this project

The dw-proton int3 hack is `#ifdef __x86_64__`-guarded. In a native arm64 CrossOver:
- The hack **compiles out entirely**
- `needs_int3_hack()`, `int3_stub`, and the spoof branch vanish
- `asm("int3")` is meaningless on ARM (would need `brk #0` equivalent written from scratch)

**Current mitigation:** Pin to x86_64 CrossOver 26.2 base. The DIY build produces x86_64 Wine under Rosetta 2, which is exactly where the hack compiles.

---

## 6. CrossOver vs. Proton Wine Differences

| Component | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | Classic multilib / WoW64 |
| Graphics driver | `winemac.drv` (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics backends | D3DMetal, DXMT, DXVK+MoltenVK | DXVK, VKD3D over native Vulkan |
| Synchronization | MSync (kqueue / Mach semaphores) | esync / fsync (eventfd / futex) |
| Anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

**Critical implication:** dw-proton patches were written against Proton's Wine tree. They **cannot be assumed to apply cleanly** to CrossOver's `winecx` + `win32on64` fork. Rebase conflicts are expected at milestone 6.

---

## 7. Troubleshooting Architecture Issues

### "Binary killed with exit 137"

- **Cause:** Broken bundle seal or `com.apple.provenance` xattr
- **Fix:** Re-run `swap-into-crossover.sh` on a fresh CrossOver copy, then re-seal with the verified recipe above

### "Library not loaded: @rpath/libgnutls.30.dylib"

- **Cause:** `ntdll.so` missing the `lib64` rpath (the rpath regression fixed in [13-working-solution.md](13-working-solution.md))
- **Fix:** `install_name_tool -add_rpath "@loader_path/../../../lib64" ntdll.so`

### "Wine version mismatch"

- **Cause:** Swapped modules built against different Wine ABI than CrossOver 26.2
- **Fix:** Ensure build uses CrossOver 26.2 source; verify with `wine --version`

### AVX/AVX-512 SIGILL under Rosetta

- **Cause:** Rosetta 2 doesn't translate AVX-512 instructions (macOS 15 added AVX/AVX2, but not AVX-512)
- **Impact:** ACE may probe for AVX and crash
- **Mitigation:** Not yet addressed in patches; monitor [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md)

---

## 8. Related Documentation

| Document | Covers |
|---|---|
| [04-building-crossover-wine.md](04-building-crossover-wine.md) | Toolchain, dependencies, configure flags, build steps |
| [05-swapping-into-crossover.md](05-swapping-into-crossover.md) | CXPatcher mechanism, binary swap, code-signing, SIP |
| [13-working-solution.md](13-working-solution.md) | The complete working patch set and deployment |
| [08-risks-unknowns-open-questions.md](08-risks-unknowns-open-questions.md) | Risk register, contradictions, open questions |
| [07-rosetta-and-windows-spoofing.md](07-rosetta-and-windows-spoofing.md) | Rosetta fingerprint surface, OS spoofing levers |

---

## Conventions

- **Confidence tags:** `[confidence: high/medium/low]` on claims where evidence varies
- **⚠️ VERIFIER CAUTION:** Adversarial fact-check corrections — do not skip these
- **Architecture notes:** macOS-specific unknowns are called out explicitly; most primary evidence is Linux/Proton

*This page is part of the Engineering Reference suite. For user-facing setup, see [installation.md](installation.md). For the complete solution narrative, see [13-working-solution.md](13-working-solution.md).*
