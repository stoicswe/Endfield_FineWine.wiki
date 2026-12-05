# The Working Solution

> **Status:** ✅ Working — Arknights: Endfield reaches the login screen on Apple Silicon macOS under a custom-patched CrossOver Wine.
>
> **Date verified:** 2026-07-14
> **Reference machine:** Apple M3, macOS 26.5.2, CrossOver 26.3.0 (Wine 11.0, x86_64 under Rosetta 2)

This page documents how Endfield_FineWine makes **Arknights: Endfield** launch and run on Apple Silicon macOS. It covers the root cause of the failure, the two novel Rosetta 2 fixes, the complete patch set, deployment into CrossOver, and operational notes for day-to-day use.

---

## 1. Overview

Before this work, CodeWeavers rated Arknights: Endfield as **"Installs, Will Not Run"** on macOS. The Gryphlink launcher would render a single frame (~1 ms) and then the app was force-quit by the game's anti-cheat stack. The community consensus was that CrossOver + Endfield could not work.

The working solution changes that:

| Component | Status |
|---|---|
| VMProtect / TenProtect "tpshell" protector (`EndfieldBase.dll`) | ✅ Bypassed |
| ACE Anti-Cheat (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-BASE.sys`) | ✅ Fully passes — no more driver-error-13 |
| Unity engine (`unityplayer.dll`, `GameAssembly.dll`) | ✅ Loads and initializes |
| Graphics via Apple D3DMetal | ✅ `using d3dmetal as the graphics backend` |
| Login screen | ✅ Renders; game playable to account login |

> **Engine correction:** Runtime analysis proved Endfield is **Unity IL2CPP**, not Unreal Engine 5 as early research suggested. This matters because it rules out Unreal-specific compatibility fixes and confirms the DX11/D3DMetal path is the correct one.

---

## 2. How It Works

Arknights: Endfield was blocked by two independent layers, executed in sequence:

```bash
STAGE 1 — Protector self-check (tpshell / EndfieldBase.dll, VMProtect/TenProtect)
          └─ macOS: FAILS HERE — execute-fault → collided-unwind loop → stack overflow

STAGE 2 — ACE init (kernel driver shim + dispatcher detection + timing)
          └─ macOS: UNREACHED — the game never gets this far on stock CrossOver
```bash

The fix is a **user-space Wine patch set** applied to CrossOver's Wine 11.0. It does not bypass anti-cheat; it changes the Wine environment so the game's own protection services run as they do on Windows.

### 2.1 The Two Novel Discoveries (Rosetta 2 Bugs)

Both fixes live in `dlls/ntdll/unix/signal_x86_64.c` (Wine's x86_64 Unix signal handler, `segv_handler`). They fix bugs in how Apple's **Rosetta 2** translates and raises CPU exceptions for x86_64 instructions on ARM64 hardware.

#### Bug 1: Rosetta faults on a multi-byte NOP (`0F 1F`)

- **Problem:** VMProtect emits multi-byte `0F 1F` NOPs pervasively (100,000+ per launch — e.g. `0F 1F C1` = `nop ecx`). On real x86 hardware these are valid no-ops with zero side effects. Under Rosetta 2, some forms erroneously raise an illegal-instruction fault (`EXC_BAD_INSTRUCTION`). Wine's SEH handler then enters a recursive fault loop ("collided unwind") and stack overflows before the game loads.
- **Fix:** When an illegal-instruction fault is received on `0x0F 0x1F`, decode the instruction length (ModR/M, optional SIB byte, and displacement) and increment `RIP` past the instruction. A `0F 1F /0` NOP has **zero side effects**, so skipping it is semantically exact and safe.
- **Result:** The protector runs cleanly; ACE loads.

#### Bug 2: Rosetta mis-classifies privileged instructions (`mov reg, cr3`)

- **Problem:** The ACE kernel driver (`ACE-BASE.sys`) reads the `CR3` control register (`mov rbx, cr3`) as an anti-virtual-machine probe. On real x86 hardware or Linux KVM/Wine, executing this in user space causes a General Protection Fault (`#GP`), which Wine converts to `EXCEPTION_PRIV_INSTRUCTION`. ACE's SEH handler catches it and continues. Under Rosetta 2, however, `mov rbx, cr3` generates an *invalid opcode* fault instead of `#GP`. Wine translated this to `EXCEPTION_ILLEGAL_INSTRUCTION`. ACE received the wrong exception code, failed internal verification, and aborted with **"driver error 13"**.
- **Fix:** In `segv_handler`, before defaulting to `EXCEPTION_ILLEGAL_INSTRUCTION`, inspect the faulting opcode with Wine's existing `is_privileged_instr()`. If the instruction is privileged, deliver `EXCEPTION_PRIV_INSTRUCTION` matching Linux behavior.
- **Result:** ACE's anti-VM check passes completely.

> Both are **general CrossOver-on-Apple-Silicon bugs** — they affect any VMProtect/TenProtect or kernel anti-cheat title (cf. WineHQ Bug 45083) and are worth upstreaming to CodeWeavers.

---

## 3. The Complete Patch Set

Applied to CrossOver 26.3's Wine 11.0 (`build/wine-src`). Total: **8 files, ~394 lines**.

| File | Origin | Purpose |
|---|---|---|
| `dlls/ntdll/unix/signal_x86_64.c` | **NEW — Endfield_FineWine** | `0F 1F` NOP-skip **+** privileged-instruction (`mov cr3`) → `PRIV_INSTRUCTION`. The two Rosetta fixes. |
| `dlls/kernel32/module.c` | dw-proton | int3-stub `KiUser*Dispatcher` spoof (fired 2×). |
| `dlls/ntdll/unix/sync.c` | dw-proton | `NtDelayExecution` via QPC (ACE timing sensitivity). |
| `dlls/ntoskrnl.exe/{ntoskrnl.c,.spec,_private.h,sync.c}` | dw-proton | 17 `ntoskrnl.exe` em-backports ACE's driver calls. |
| `dlls/win32u/vulkan.c` | Build fix | `SONAME_LIBVULKAN` fallback (minimal build compiles). |

Patch folders:
- `patches/x64/stage1-macos/` — the Rosetta fixes
- `patches/x64/stage2-dwproton/` — the dw-proton set

The `signal_x86_64.c` patch also contains an optional `CWC-ILLEGAL-INSTR` debug `ERR` line (harmless, fires 0×; remove for production).

---

## 4. Deployment: Surgical Swap into CrossOver

Instead of replacing the entire monolithic CrossOver app (which bundles proprietary components, custom Clang builds, and graphics runtimes), the solution builds a **minimal 64-bit-only Wine** and swaps **only three core modules** into a copy of `CrossOver.app`. All other libraries (graphics, audio, window management, fonts, TLS) remain stock CodeWeavers binaries.

| Module | Location in CrossOver | Responsibility |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | Rosetta 2 signal fixes, NOP skip, QPC timing |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | `KiUser*Dispatcher` int3 spoof |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | 17 backported NT kernel functions |

### 4.1 The `LC_RPATH` / `cxcompatdb.so` Dependency (Critical)

CrossOver's `ntdll.so` dynamically loads `cxcompatdb.so` at process startup to configure graphics backends (e.g. `CX_GRAPHICS_BACKEND=d3dmetal`). `cxcompatdb.so` depends on `@rpath/libgnutls.30.dylib` in `lib64/`.

dyld resolves rpaths through the **calling binary** (`ntdll.so`). Because the minimal Wine build did not carry CrossOver's custom rpath, `cxcompatdb.so` silently failed to load, falling back to WineD3D and producing error `80004005` (DirectX device creation failure).

**Fix:** Bake `@loader_path/../../../lib64` directly into `ntdll.so`'s `LC_RPATH` using `install_name_tool`:

```bash
install_name_tool -add_rpath "@loader_path/../../../lib64" \
  "$CXR/lib/wine/x86_64-unix/ntdll.so"
```bash

This ensures D3DMetal initializes correctly. This step is automated in `scripts/swap-into-crossover.sh`.

### 4.2 Bundle Identifier Isolation

If the patched app keeps `CFBundleIdentifier` as `com.codeweavers.CrossOver`, macOS Launch Services considers both apps interchangeable. Bottle-created launchers may delegate to the original `CrossOver.app`, bypassing the patched modules and causing an instant crash.

**Fix:** Change `CFBundleIdentifier` in `Contents/Info.plist` to `com.codeweavers.CrossOvEF` (25 characters, byte-identical length to stock). Patch the seed launcher archives (`Menu Helper.cpbz2` and `Bottle Helper.cpbz2`) so newly created app launchers always route to the patched build.

---

## 5. Reproduce from Scratch

### Prerequisites

| Requirement | Detail |
|---|---|
| Mac | Apple Silicon (M-series). Intel is not supported. |
| macOS | 15 (Sequoia) or newer; tested on 26.5 and 27.0. |
| Rosetta 2 | Required (`softwareupdate --install-rosetta --agree-to-license`). |
| CrossOver | **26.3** specifically (modules must match Wine 11.0 ABI). Licensed install. |
| Xcode CLT | `xcode-select --install` |
| Homebrew | [brew.sh](https://brew.sh) (Apple Silicon, `/opt/homebrew`) |
| Disk / time | ~5 GB for the build tree; build takes ~20–60 min. |

### Step 1: Build the Patched Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# One shot: deps → fetch → apply → configure → build (~20-60 min)

./scripts/build-wine.sh all
```bash

Or step by step:

```bash
./scripts/build-wine.sh deps       # Homebrew: bison, mingw-w64, meson, pkg-config, ...
./scripts/build-wine.sh fetch      # download CrossOver 26.3 Wine source (~142 MB)
./scripts/build-wine.sh apply      # git apply all patches
./scripts/build-wine.sh configure  # 64-bit-only, under arch -x86_64 (Rosetta host)
./scripts/build-wine.sh build      # make -j
```bash

Notes:
- **No `cx-llvm` / `win32on64` needed.** Endfield is 64-bit only, so this builds a 64-bit-only Wine with the standard toolchain.
- The build is intentionally **minimal** (no bundled fonts/TLS/graphics libs). That's fine: we swap only 3 core modules into CrossOver, which already provides everything else.

### Step 2: Deploy into CrossOver (Scripted, Recommended)

```bash
./scripts/swap-into-crossover.sh
```bash

This:
1. Copies `/Applications/CrossOver.app` into a staging folder
