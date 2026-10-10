# Executive Summary — Project History

> **Project Status:** ✅ **Working** (verified 2026-09-23)
> **Last Updated:** 2026-09-23
> **Tested On:** Apple M4 Pro (24 GB), macOS 27.0, CrossOver 26.3.0

---

## 1. What Is Endfield_FineWine?

**Endfield_FineWine** is a compatibility project that enables **Arknights: Endfield** to run on Apple Silicon Macs through a **custom-patched CrossOver Wine**. The project delivers the first known working setup for this game on macOS, where CodeWeavers officially rated it *"Installs, Will Not Run"* and the community consensus held that CrossOver + Endfield was impossible.

### Quick Facts

| Attribute | Value |
|---|---|
| **Project Name** | Endfield_FineWine |
| **Target Game** | Arknights: Endfield (Gryphline / Hypergryph) |
| **Target Platform** | Apple Silicon Macs (M-series; Intel not supported) |
| **Base Software** | CrossOver 26.3 (Wine 11.0) |
| **Graphics Backend** | DXMT (`-force-d3d11`) + D3DMetal / Metal |
| **Anti-Cheat** | ACE (Anti-Cheat Expert) — **not bypassed**, compatibility layer only |
| **License** | Scripts/docs: MIT · Patches: LGPL-2.1-or-later (Wine) |
| **GitHub** | [stoicswe/Endfield_FineWine](https://github.com/stoicswe/Endfield_FineWine) |

---

## 2. The Problem

### 2.1 The Compatibility Wall

Arknights: Endfield is protected by two layers that historically block Wine-based compatibility:

1. **VMProtect / TenProtect ("tpshell")** — an anti-tamper protector (`EndfieldBase.dll`) that runs before the game's anti-cheat.
2. **ACE (Anti-Cheat Expert)** — Tencent's kernel-driver-based anti-cheat (`ACE-BASE.sys`, `ACE-Service64.exe`).

On macOS through CrossOver, the game did not launch at all. CodeWeavers' compatibility test showed the Gryphlink launcher rendering **a single ~1 ms frame and then the app being force-quit** by ACE.

### 2.2 Why Linux Had Already Solved It

The Linux Proton fork **dw-proton (Dawn Winery)** made Endfield launch on Linux by porting four Wine patches:

| Patch | Purpose |
|---|---|
| `int3`-stub spoof of `KiUserApcDispatcher` / `KiUserCallbackDispatcher` | Defeats ACE's dispatcher-hook / environment probe |
| `ntoskrnl.exe` "em-backports" (17 kernel routines) | Implements/stubs kernel functions ACE calls |
| `NtDelayExecution` via QPC | Reimplements relative waits for timing-sensitive ACE checks |
| (Historical) wintrust signature-check bypass | Removed from dw-proton; macOS-irrelevant |

The macOS port was considered **impossible** because:
- CrossOver's Wine on Apple Silicon is an **x86_64 build translated by Rosetta 2**, adding a translation layer the Linux fix never had to survive.
- The `int3` hack is `#ifdef __x86_64__` — it only compiles into an x86_64 Wine, and CrossOver is moving toward native arm64.
- ACE may fingerprint the **Rosetta environment** specifically (CPUID `VirtualApple` brand string, missing AVX-512).
- No one had captured the **actual failure signature** of Endfield on stock CrossOver/macOS.

---

## 3. The Solution

### 3.1 How It Works (Summary)

The project combines **two novel Rosetta 2 signal-handling bug fixes**, a port of the Linux **dw-proton** anti-cheat patches, dynamic linker `LC_RPATH` corrections, and surgical module replacement into CrossOver.

```mermaid
flowchart TD
    Game["Endfield.exe (Unity IL2CPP, 64-bit)"] --> Armor["Protector Armor (VMProtect / TenProtect)"]
    Armor -->|0F 1F multi-byte NOPs| RosettaFix1["Rosetta Fix 1: Decode & skip NOP faults"]
    RosettaFix1 --> ACE["ACE Anti-Cheat (ACE-BASE.sys)"]
    ACE -->|mov cr3 privileged probe| RosettaFix2["Rosetta Fix 2: Deliver EXCEPTION_PRIV_INSTRUCTION"]
    Armor -->|KiUser*Dispatcher hooking| Spoof["kernel32.dll int3 dispatcher spoof"]
    ACE -->|Kernel routines| Ntoskrnl["ntoskrnl.exe 17 backported functions"]
    ACE -->|Timing checks| QPC["ntdll.so NtDelayExecution relative QPC wait"]
    Game --> Unity["Unity Engine Renderer"]
    Unity -->|"DirectX 11 (-force-d3d11)"| DXMT["DXMT (D3D11 → Metal translation)"]
    DXMT --> Metal["Apple Silicon GPU (Metal 3 / 4)"]
```

### 3.2 The Two Novel Rosetta 2 Bug Fixes

Both fixes reside in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler) and fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

#### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs by the hundreds of thousands. Under standard x86 hardware these are valid no-ops with zero side effects. Under Rosetta 2, some forms of `0F 1F` erroneously raise an illegal-instruction fault, triggering Wine's SEH exception handling and causing an infinite recursive fault loop ("collided unwind") and stack overflow before the game even loaded.
- **Fix:** When an illegal instruction fault is received on `0x0F 0x1F`, decode the instruction length (mod/rm, SIB byte, and displacement) and increment `RIP` past the instruction.
- **Result:** VMProtect executes smoothly without crashing.

#### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

- **Problem:** The ACE kernel driver reads the `CR3` control register (`mov rbx, cr3`) as an anti-VM probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches `EXCEPTION_PRIV_INSTRUCTION` and continues. Under Rosetta 2, however, executing `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this into `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.
- **Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.
- **Result:** ACE's anti-VM check passes completely.

> **Note:** Both are general CrossOver-on-Apple-Silicon bugs (they affect any VMProtect/TenProtect/kernel-anti-cheat title, cf. WineHQ Bug 45083) and are worth reporting to **CodeWeavers**.

### 3.3 The Anti-Cheat Port (from Linux dw-proton)

Linux's [dw-proton (Dawn Winery)](https://dawn.wine/) solved ACE anti-cheat execution under Proton. We ported these patches to CrossOver's Wine 11.0:

1. **`ntoskrnl.exe` backports (17 kernel routines):** ACE communicates with its Windows kernel driver (`ACE-BASE.sys`) which expects standard NT kernel exports. We backported implementations and stubs for missing functions:
   - Guarded mutex primitives: `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex`
   - Process and session metadata: `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetProcessThread`, `PsGetProcessImageFileName`, `SeLocateProcessImageName`
   - Token & security: `PsReferencePrimaryToken`
   - Bug check callbacks: `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback`
   - Memory & thread tracking: `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState`
2. **`KiUser*Dispatcher` int3 spoof (`kernel32.dll`):** **tpshell** (VMProtect/TenProtect in `EndfieldBase.dll`) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence and intercept dispatchers. The patch spoofs `GetProcAddress` for these symbols to return an `int3` stub, satisfying the hook without exposing real dispatcher addresses.
3. **`NtDelayExecution` via QPC timing (`ntdll.so`):** ACE performs timing checks sensitive to sleep granularity. Replacing relative waits with high-resolution QueryPerformanceCounter (QPC) spin loops avoids anti-cheat timeouts.

### 3.4 The Surgical Module Swap Architecture

Instead of compiling and replacing the entire monolithic CrossOver app, we build a **minimal 64-bit-only Wine** and swap **only three core modules**:

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal handling fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

#### The `LC_RPATH` / `cxcompatdb.so` Dependency

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g., `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`. dyld resolves rpaths through the calling binary (`ntdll.so`). Because our minimal build did not carry the custom rpath, `cxcompatdb.so` would silently fail to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

Our scripts (`swap-into-crossover.sh` and `PatcherEngine.swift`) bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`, ensuring D3DMetal initializes correctly.

---

## 4. Performance

### 4.1 Real-World Benchmarks

Tested on an Apple **M4 Pro** (MacBook Pro 12-core, 24 GB), macOS 27.0, CrossOver 26.2/26.3 — **120 FPS on Max settings** using **DXMT + `-force-d3d11`** with **GPTK4 (highly recommended)**, ~8–12 GB RAM.

| Mac Tier | Configuration | Expected FPS |
|---|---|---|
| M4 Pro / M3 Pro / M4 Max (24 GB+) | **Max Settings**, DXMT + `-force-d3d11` + GPTK4 | **~120 FPS** (occasional minor stutters) |
| M4 Pro / M3 Pro (D3DMetal fallback) | Medium, 100% render scale, D3DMetal | ~60 FPS |
| Base M1 / M2 / M3 / M4 (16 GB) | Medium / Low, DXMT + `-force-d3d11` + GPTK4 | ~45–60 FPS |
| MacBook Air (any chip) | ❌ **Not recommended** — no active cooling | — |

### 4.2 Bottleneck Summary

Gameplay performance is overwhelmingly **CPU and RAM bound**, not GPU:

1. **Rosetta 2 JIT overhead** — every x86_64 instruction block is translated to ARM64 at runtime; tpshell's VMProtect obfuscation dramatically increases the number of unique instruction blocks that must be JIT-compiled.
2. **Unity IL2CPP single-threaded render dispatch** — the game's main thread is extremely hot.
3. **Unified memory pressure** — 5–6 GB GPU VRAM competes directly with the OS and game for the same physical RAM pool.

> [!IMPORTANT]
> **Apple Game Porting Toolkit v4 (GPTK4) is highly recommended.** The 120 FPS benchmark and ~50% RAM reduction (~8–12 GB) were achieved with the GPTK4 patch installed. Running without GPTK4 can cause severe stuttering, lower framerates, and shader translation bottlenecks.

> [!WARNING]
> **Do NOT enable NVIDIA DLSS** in the graphics settings — it causes a black screen under DXMT. Use **TAAU** or **AMD FSR3** for upscaling.

---

## 5. What This Is (and Is Not)

### 5.1 What This Is

- A set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them.
- **Compatibility work** — the same category as Valve's Proton on Linux. No in-game advantage, no modified game logic, no DRM circumvention.

### 5.2 What This Is NOT

- This project does **NOT** bypass anti-cheat, but rather adjusts the CrossOver environment to allow for Endfield's anti-cheat services to run uninterrupted.
- It does **NOT** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.

### 5.3 Scope & Ethics

- **Own the game.** Running the game in an unsupported configuration may violate its Terms of Service; that risk is yours (see [LICENSE](LICENSE)).
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.

---

## 6. Quick Start

### 6.1 Using the Patcher.app

Use the latest available release patcher found on the [releases page](https://github.com/stoicswe/Endfield_FineWine/releases).

The patcher can also install **Apple's GPTK4 / D3DMetal** if you mount the *"Evaluation environment for Windows games …"* DMG first — it is never bundled or redistributed, only read from the copy you supply.

### 6.2 Manual Build and Installation

#### Dependencies

| | |
|---|---|
| **Mac** | Apple Silicon (M-series); **Intel not supported** |
| **macOS** | 15 (Sequoia) or newer — tested on 27.0 / 26.5 |
| **Rosetta 2** | required: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **26.3**, licensed, from [codeweavers.com](https://www.codeweavers.com/crossover) |
| **Xcode CLT / Homebrew** | `xcode-select --install` · [brew.sh](https://brew.sh) |
| **Disk / time** | ~5 GB for the build tree; build ~10 min on