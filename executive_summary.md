# Executive Summary

> **Page:** Project History → Executive Summary
> **Project:** Endfield_FineWine — *Arknights: Endfield* on Apple Silicon
> **Status:** ✅ Working (verified on Apple Silicon, macOS 15+)
> **Last updated:** November 2026

---

## In One Paragraph

**Endfield_FineWine** is a compatibility project that makes **Arknights: Endfield** — a Unity IL2CPP game protected by Tencent's **ACE (Anti-Cheat Expert)** — run on Apple Silicon Macs through a **custom-patched CrossOver Wine**. CodeWeavers rated the game *"Installs, Will Not Run"* and the community considered CrossOver + Endfield impossible. This project is the first known working setup: it fixes two previously-undiscovered **Rosetta 2 CPU bug classes**, ports the Linux **dw-proton** anti-cheat patches to CrossOver's Wine 11.0, and surgically swaps only a handful of Wine modules into a copy of CrossOver — leaving the rest of CodeWeavers' proprietary stack intact. The result is a near-native macOS gaming experience (120 FPS on an M4 Pro at max settings) with the full engineering write-up of how it was found.

> **Scope & ethics:** This is compatibility work in the same category as Valve's Proton on Linux. It does **not** bypass anti-cheat — it adjusts the Wine environment so Endfield's anti-cheat services can run uninterrupted. No in-game advantage, no modified game logic, no DRM circumvention. Running the game in an unsupported configuration may violate its Terms of Service; that risk is the user's. Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## The Problem

Arknights: Endfield was blocked on macOS by **three independent layers**, each of which had to be solved:

| Layer | Component | Why it blocked macOS |
|---|---|---|
| **1. Protector** | VMProtect / TenProtect ("tpshell") in `EndfieldBase.dll` | Rosetta 2 mis-handles the protector's exception-driven control flow |
| **2. Anti-cheat** | ACE (`ACE-BASE64.dll`, `ACE-Service64.exe`, kernel driver `ACE-BASE.sys`) | Calls `ntoskrnl.exe` exports Wine doesn't implement; probes the environment |
| **3. Graphics** | Unity IL2CPP renderer (DX11 / DX12 / Vulkan) | DX12 white-screens under CrossOver; DX11 needs the right backend |

On Linux, the **dw-proton** (Dawn Winery) project had already solved layers 2 and 3 for Proton. The macOS-specific blocker was **layer 1** — a fault class that no public Linux report showed and that dw-proton does not fix.

---

## The Solution

The project combines **four categories of work**:

### 1. Two Novel Rosetta 2 Bug Fixes (the parts nobody had solved)

Both live in `dlls/ntdll/unix/signal_x86_64.c` and fix how Apple's Rosetta 2 delivers CPU exceptions for x86_64 instructions on ARM64:

- **Bug 1 — Rosetta faults on a multi-byte NOP (`0F 1F`).** VMProtect emits hundreds of thousands of these valid no-op instructions; Rosetta raises an illegal-instruction fault on some forms, triggering an infinite SEH unwind loop. **Fix:** decode the NOP length and skip it.
- **Bug 2 — Rosetta mis-classifies privileged instructions (`mov reg, cr3`).** ACE reads `CR3` as an anti-VM probe. On real hardware this is a `#GP` → `EXCEPTION_PRIV_INSTRUCTION`; under Rosetta it arrives as an *invalid opcode*, so ACE fails with "driver error 13". **Fix:** detect privileged instructions and deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux.

Both are **general CrossOver-on-Apple-Silicon bugs** affecting any VMProtect/TenProtect/kernel-anti-cheat title (cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

### 2. The dw-proton Anti-Cheat Port

Ported from Linux's dw-proton to CrossOver's Wine 11.0:

- **17 `ntoskrnl.exe` kernel backports** — guarded mutexes, process/session metadata, token & security, bug-check callbacks, memory/thread tracking.
- **`KiUser*Dispatcher` int3 spoof** (`kernel32.dll`) — defeats tpshell's dispatcher probe.
- **`NtDelayExecution` via QPC** (`ntdll.so`) — high-resolution timing for ACE's timing checks.
- **Later (Oct 2026):** the `ace-core/` set adds the 7 new `ntoskrnl.exe` imports the late-2026 `ACE-CORE*.sys` driver requests, calls `DriverInit` with kernel return-address bits so ACE-CORE's entry check passes, and ships an `lsass.exe` stub.

### 3. Surgical Module Swap

Instead of rebuilding the entire monolithic CrossOver app, the project builds a **minimal 64-bit-only Wine** and swaps **only the core modules** into a copy of CrossOver:

| Module | Location | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/` | Rosetta signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/` | 17 backported NT kernel functions |
| `lsass.exe` *(new)* | `lib/wine/x86_64-windows/` | ACE-CORE process-list requirement |
| `wineserver` *(Oct 2026)* | `bin/` | Token/directory kernel objects for ACE-CORE |

Everything else — graphics, audio, window management, fonts, TLS — stays stock CodeWeavers. A critical detail: `ntdll.so` needs `@loader_path/../../../lib64` baked into its `LC_RPATH` so CrossOver's `cxcompatdb.so` can load `libgnutls` and initialize D3DMetal.

### 4. Graphics Backend Selection

The recommended configuration is **DXMT + `-force-d3d11`**:

- DXMT is a full native D3D11→Metal implementation (4.7 MB), not a shim.
- It uses ~8–12 GB RAM vs D3DMetal's ~16 GB — up to **50% less**.
- DLSS works through MetalFX when DXMT includes the [NGX resource-parameter fix](technical.md#dlss-under-dxmt-stock-and-patched-builds); otherwise use TAAU or AMD FSR3.
- GPTK4 is **optional** — it upgrades the separate D3DMetal backend, not DXMT.

---

## Project Timeline

| Date | Milestone | Outcome |
|---|---|---|
| **2026-07-14** | Milestone 1 — captured the real failure signature | Protector exception loop in `EndfieldBase.dll`, not a kernel wall |
| **2026-07-14** | Stage 1 solved — Rosetta NOP fix | Protector runs; ACE loads |
| **2026-07-14** | Stage 2 solved — dw-proton port | **Login screen reached** — first known working setup |
| **2026-07-15** | Graphics renderer lessons | DX11 required; DX12 white-screens |
| **2026-07-16** | `ntdll.so` rpath regression | Fixed; D3DMetal initializes correctly |
| **2026-09** | Performance measurements | 120 FPS on M4 Pro; 16 GB Macs playable |
| **2026-09-20** | Mod injection research | XXMI/EFMI analysis; `proxy_d3d11` chain fix |
| **2026-09-21** | Mod chain integration | `swap-into-crossover.sh` + Patcher app support |
| **2026-09-23** | Verified on multiple machines | M4 Pro, M3, base M4 16 GB |
| **2026-10** | ACE-CORE regression | Late-2026 update broke launch (`0x65636157`) |
| **2026-10-15** | ACE-CORE fix ported | Hardware-verified; game playable again |
| **2026-11** | ARM support, launcher fixes | CrossOver ARM experimental; black margin fixed; D3DMetal glue mismatch fixed |
| **2026-11-14/15** | FineWine runtime spike | Upstream Wine on Apple Silicon without CrossOver (research) |

---

## Key Technical Discoveries

### The Two Rosetta Fixes

These are the project's original contributions — the parts nobody had solved publicly:

1. **`0F 1F` NOP skip.** Rosetta 2 raises `EXC_BAD_INSTRUCTION` on multi-byte NOPs that are valid on real x86. VMProtect emits them pervasively. Wine's existing `handle_cet_nop` had a case for `0F 1E` (CET) but not `0F 1F`. Adding the case and decoding the instruction length clears the protector.

2. **Privileged-instruction classification.** ACE's `mov rbx, cr3` anti-VM probe must arrive as `EXCEPTION_PRIV_INSTRUCTION`, not `EXCEPTION_ILLEGAL_INSTRUCTION`. Wine's `is_privileged_instr()` already knows how to classify it; the fix routes the Rosetta fault through it.

### The ACE-CORE Regression (Oct 2026)

A late-2026 game update replaced `ACE-BASE.sys` with a new `ACE-CORE*.sys` driver that **deliberately bug-checks** (`KeBugCheckEx 0x65636157`) during `DriverEntry`. The root cause: ACE-CORE inspects the **return address** of its `DriverInit` call and refuses to continue when it isn't a kernel address. The fix (ported from `mary-ext/crossover-wine-endfield`) ORs `0xFFFF800000000000` into the return address on the stack before jumping to `DriverInit`, so ACE's check passes. A second requirement — a running `lsass.exe` — is satisfied by a stub shipped with the patcher.

### The Graphics Lesson

DX12 fails under CrossOver 26.3 (`vkd3d` can't compile the game's DXIL shaders → white screen). The game must run in **DirectX 11** (via the launcher's "Launch with DirectX 11" or `-force-d3d11`) or **Vulkan** (via the patched MoltenVK). Setting the CrossOver *backend* to D3DMetal is not enough — the game itself must be on a DX11 or Vulkan path.

---

## Current Status

| Area | Status | Notes |
|---|---|---|
| **x64 (Rosetta) — game launch** | ✅ Working | Verified on M4 Pro, M3, base M4 16 GB |
| **x64 — ACE anti-cheat** | ✅ Passing | User-mode path runs; kernel drivers load and self-terminate (cosmetic) |
| **x64 — Graphics (DXMT + DX11)** | ✅ 120 FPS | Recommended path |
| **x64 — Graphics (D3DMetal)** | ✅ Working | Slower, ~16 GB RAM |
| **x64 — Vulkan** | ✅ Working | Via patched MoltenVK 1.4.2 |
| **x64 — Mods (EFMI)** | ✅ Working | With `proxy_d3d11` chain fix |
| **ARM (CrossOver ARM preview)** | 🔄 Experimental | Game loads into world on Vulkan; ACE drivers don't start; playable but untested long sessions |
| **FineWine runtime (no CrossOver)** | 🔄 Research | Upstream Wine on Apple Silicon; x64 via FEX; DXMT works; GPTK cannot be used |
| **Launcher (Gryphline)** | ⚠️ Workaround | QtWebEngine renderer crashes on GUI path; use `wine --cx-app` |

---

## Project Structure

```text
Endfield_FineWine/
├── patches/              # Wine patches (LGPL-2.1, dw-proton provenance)
│   ├── x64/stage1-macos/ # The two Rosetta fixes + launcher alpha
│   ├── x64/stage2-dwproton/ # ACE anti-cheat port
│   └── ARM/              # CrossOver ARM patches
├── scripts/              # Build, swap, bottle, launch, capture
├── patcher-app/          # FineWine Patcher.app (SwiftPM GUI)
├── docs/                 # User guides + engineering write-up
│   ├── installation.md
│   ├── graphics-performance.md
│   ├── troubleshooting.md
│   └── project-information/  # Research archive
├── mod-injection/        # XXMI/EFMI research
└── .github/workflows/    # CI, nightly, wiki generator
```text

---

## Getting Started

### For Users

1. **Download the latest patcher** from the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).
2. **Patch CrossOver first**, then create the bottle and install the Gryphline launcher **from the patched app** (order matters — see [installation.md](installation.md#4-create-the-bottle-and-install-the-game)).
3. **Launch with DirectX 11** from the Gryphline launcher.

Full guide: **[docs/installation.md](installation.md)**

### For Developers

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine

./scripts/build-wine.sh all          # Build the patched Wine (~10 min on M4)
./scripts/swap-into-crossover.sh     # Deploy into a copy of CrossOver
./scripts/create-bottle.sh           # Create the "Arknights Endfield" bottle
open /Applications/CrossOver_Endfield_Patch.app
```text

Requirements: Apple Silicon, macOS 15+, Rosetta 2, CrossOver 26.3 (licensed), Xcode CLT, Homebrew.

---

## Related Documentation

### User Guides

- [Installation & setup](installation.md) — build, deploy, bottle, launch
- [Graphics & performance](graphics-performance.md) — backends, GPTK4, Vulkan
- [Troubleshooting](troubleshooting.md) — common failures and fixes
- [Performance on 16 GB Macs](14-performance-on-16
