# Patch and Script Reference

*Part of the **How It Works** section of the Endfield_FineWine wiki*  

This page documents the **patches** that make Arknights: Endfield run on Apple Silicon macOS under a custom‑patched CrossOver Wine, and the **scripts** that automate building, deploying, and using those patches.  

> **TL;DR** – Build a minimal 64‑bit Wine under Rosetta 2, apply the two Rosetta fixes and the dw‑proton anti‑cheat patches, swap the three patched modules into a copy of CrossOver, re‑sign the bundle, create a bottle, install the game, and launch with DirectX 11.  

---  

## 1. Overview of the Patch Set

The project uses **two independent layers of patches** that together solve the launch blocker:

| Stage | Patch family | Purpose | Where it lives |
|-------|--------------|---------|----------------|
| **1** | **Rosetta 2 signal‑handling fixes** | Prevents Rosetta from raising illegal‑instruction faults on multi‑byte NOPs (`0F 1F`) and on privileged instructions (`mov cr3`). | `patches/stage1-macos/` |
| **2** | **dw‑proton anti‑cheat patches** | Implements missing NT kernel functions, spoofs the `KiUser*Dispatcher` entry points, and adds timing‑sensitive `NtDelayExecution` handling. | `patches/stage2-dwproton/` |

Both stages are required: the Rosetta fixes let the game’s **VMProtect/TenProtect** protector run, and the dw‑proton patches let **ACE** (Anti‑Cheat Expert) initialise and load its kernel driver.  

### 1.1 Patch inventory (high‑level)

| File (relative to repo root) | Function / Symbol | What it does | Confidence |
|------------------------------|-------------------|--------------|------------|
| `dlls/ntdll/unix/signal_x86_64.c` | `handle_cet_nop` (case `0x1F`) | Decodes and skips multi‑byte NOP instructions (`0F 1F …`). | **high** |
| `dlls/ntdll/unix/signal_x86_64.c` | `is_privileged_instr` check in `segv_handler` | Delivers `EXCEPTION_PRIV_INSTRUCTION` instead of `EXCEPTION_ILLEGAL_INSTRUCTION` for privileged ops (e.g. `mov rbx, cr3`). | **high** |
| `dlls/kernel32/module.c` | `int3_stub` + `needs_int3_hack()` | Returns a naked `int3` (`0xCC`) stub for `KiUserApcDispatcher` / `KiUserCallbackDispatcher` when the process name matches `Endfield.exe` or `EM-Win64-Shipping.exe` (or `PROTON_ENABLE_INT3_HACK=1`). | **high** |
| `dlls/ntdll/unix/sync.c` | QPC‑based `NtDelayExecution` reimplementation | Replaces relative‑time waits with high‑resolution `QueryPerformanceCounter` + busy‑select loop. | **high** |
| `dlls/ntoskrnl.exe/ntoskrnl.c` (and related `.spec`/`.h`) | 17 `ntoskrnl.exe` em‑backports | Implements the kernel functions ACE calls (mutexes, process/session info, token handling, etc.). | **high** |
| `dlls/win32u/vulkan.c` | `SONAME_LIBVULKAN` fallback | Allows the minimal build to compile without bundled Vulkan libraries. | **medium** |

All other files are unchanged upstream Wine.  

> **Note:** The dw‑proton patches are **not** stored in a `patches/wine/` directory; they live in the submodule `dawn-winery/wine-dwproton` (branch `base`). The paths shown above are the *effective* locations after the submodule checkout.

---

## 2. Applying the Patches

### 2.1 Prerequisites

| Requirement | Command / Action |
|-------------|------------------|
| **Git** | `git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine` |
| **Homebrew** (Apple Silicon) | `brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkgconfig` |
| **Xcode Command Line Tools** | `xcode-select --install` |
| **CrossOver 26.3** (licensed) | Download from <https://www.codeweavers.com/crossover> |
| **Rosetta 2** (required for x86_64 Wine) | `softwareupdate --install-rosetta --agree-to-license` |
| **Build tools** | `brew install meson make bison flex` (plus any missing packages shown in `scripts/build-wine.sh`) |

### 2.2 Step‑by‑step patch application

```bash

# 1️⃣ Clone your fork (or the upstream repo if you have write access)

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine

# 2️⃣ Ensure you are on the correct branch (usually main)

git checkout main

# 3️⃣ Apply the Rosetta‑2 stage‑1 patches

git apply patches/stage1-macos/0001-rosetta-nop-skip.patch
git apply patches/stage1-macos/0002-rosetta-priv-instr-fix.patch

# 4️⃣ Apply the dw‑proton stage‑2 patches (the submodule must be checked out)

git submodule update --init --recursive   # ensures wine-dwproton is present
git apply patches/stage2-dwproton/0001-int3-spoof.patch
git apply patches/stage2-dwproton/0002-int3-gate.patch
git apply patches/stage2-dwproton/0003-ntoskrnl-backports.patch

# (additional 14 patches are not<unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk><unk> 17
