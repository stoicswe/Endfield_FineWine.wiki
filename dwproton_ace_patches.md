# dwproton_ace_patches

*How the dw‑proton patches make **Arknights: Endfield** launch on macOS through CrossOver Wine*

---  

## Table of Contents

1. [Overview](#overview)  
2. [The ACE anti‑cheat problem](#the-ace-anti-cheat-problem)  
3. [dw‑proton solution – the four patches](#the-dw-proton-solution)  
  - 4.1. [int3‑stub hack](#int3-stub-hack)  
  - 4.2. [ntoskrnl em‑backports](#ntoskrnl-em-backports)  
  - 4.3. [NtDelayExecution QPC reimplementation](#ntdelayexecution-qpc-reimplementation)  
  - 4.4. [wintrust signature‑check bypass (removed)](#wintrust-bypass)  
5. [How the patches fit into CrossOver on Apple Silicon](#how-the-patches-fit-into-crossover-on-apple-silicon)  
6. [Building and applying the patches](#building-and-applying-the-patches)  
7. [Verification & debugging](#verification--debugging)  
8. [Common issues & troubleshooting](#common-issues--troubleshooting)  
8. [FAQ](#faq)  
9. [References](#references)  

---  

## Overview

The **dw‑proton** project (Dawn Winery) provides a set of Wine patches that enable **Arknights: Endfield** to launch under **CrossOver** on Apple Silicon macOS.  
These patches address the **ACE (Anti‑Cheat Expert)** anti‑cheat system, which:

- Requires a real Windows kernel driver (`ACE‑BASE.sys`) that Wine cannot load.  
- Performs user‑mode checks that probe the Wine environment (e.g., `KiUser*Dispatcher` function addresses).  

dw‑proton supplies **four** patches that defeat those checks, allowing the game to reach the login screen and become playable.

---  

## The ACE anti‑cheat problem

ACE consists of:

| Component | Description |
|-----------|-------------|
| **Kernel driver** (`ACE‑BASE.sys`) | Real Windows kernel driver that must be loaded by the OS. |
| **User‑mode components** (`ACE‑Base64.dll`, `ACE‑Service64.exe`, etc.) | Interact with the kernel driver and perform environment checks (e.g., hooking `KiUser*Dispatcher`). |
| **Protector** (`EndfieldBase.dll`) | VMProtect/TenProtect “tpshell” that adds anti‑tamper checks before ACE even loads. |

Under **Linux/Proton**, dw‑proton’s patches make the game think it is running on a native Windows kernel, so ACE loads successfully. On **macOS** the situation is more complex because:

- CrossOver runs an **x86_64** Wine build under **Rosetta 2** (x86_64 → arm64).  
- The **int3‑stub hack** is guarded by `#ifdef __x86_64__`, so it only compiles for an x86_64 Wine build.  
- The **ntoskrnl** em‑backports must be compiled for the same Wine version that CrossOver ships (Wine 11.0 for CrossOver 26.3).  

If any of these pieces are missing, ACE will abort with a “driver error 13” or the game will never launch.

---  

## dw‑proton solution – the four patches

All patches live in the **`dawn-winery/wine-dwproton`** submodule (branch `base`).  
The relevant files are:

```javascript
dlls/kernel32/module.c                # int3‑stub hack
dlls/ntdll/unix/sync.c              # NtDelayExecution QPC reimplementation
dlls/ntoskrnl.exe/ntoskrnl.c          # em‑backports (18 functions)
dlls/wintrust/wintrust_main.c         # wintrust bypass (historical, removed)
```javascript

### 4.1. int3‑stub hack

**File:** `dlls/kernel32/module.c`  

**Purpose:** Defeat ACE’s detection of `KiUserApcDispatcher` / `KiUserCallbackDispatcher` by returning a **naked `int3`** (`0xCC`) instead of the real dispatcher address.  

**How it works**

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    static volatile int cache = -1;
    if (cache == -1) {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        WCHAR env[8];
        BOOL ret;
        if ((p = wcsrchr(name, L'/'))) name = p + 1;
        if ((p = wcsrchr(name, L'\\'))) name = p + 1;
        ret = (!wcsicmp(name, L"Endfield.exe")) ||
              (!wcsicmp(name, L"EM-Win64-Shipping.exe"));
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)) == 1)
            ret = TRUE;
        cache = ret;
    }
    return cache;
}

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\\t\\n" "int3\\t\\n" "int3\\t\\n" "int3\\t\\n");
}

# endif

```python

- **Guarded by `#ifdef __x86_64__`** – only compiles for an x86_64 Wine build (the only build where dw‑proton is applicable).  
- **Process‑name gate** – only `Endfield.exe` or `EM-Win64-Shipping.exe` are affected.  
- **Optional env‑var** – `PROTON_ENABLE_INT3_HACK=1` forces the hack even if the name does not match.  

**Effect:** ACE resolves `GetProcAddress("KiUserApcDispatcher")` → dw‑proton returns the `int3` stub → ACE’s dispatcher‑probe fails → the game proceeds to load the kernel driver.

### 4.2. ntoskrnl em‑backports

**File:** `dlls/ntoskrnl.exe/ntoskrnl.c` (and `.spec` export list)  

**Purpose:** Implement the kernel functions that ACE calls during its initialization. Stock Wine lacks these exports, causing ACE to abort with “unimplemented function” errors.

**List of backported functions (18 total)**  

| # | Function | What it does |
|---|----------|--------------|
| 0 | `KeAcquireGuardedMutex` / `KeReleaseGuardedMutex` | Guarded mutex primitives used for synchronization. |
| 1 | `PsGetProcessSessionId` | Returns the session ID of the current process. |
| 2 | `PsGetProcessCreateTimeQuadPart` | Returns the creation time as a 64‑bit integer. |
| 3 | `PsGetThreadProcess` | Returns the process object for the current thread. |
| 4 | `KeRegisterBugCheckCallback` / `KeRegisterBugCheckReasonCallback` / `KeDeregisterBugCheckReasonCallback` | Register / deregister bug‑check callbacks. |
| 5 | `MmGetVirtualForPhysical` | Map a physical page to a virtual address (used by ACE). |
| 6 | `PsGetProcessImageFileName` | Returns the image name of a process. |
| 7 | `SeLocateProcessImageName` | Locates a process image name in the system. |
| 8 | `PsReferencePrimaryToken` | Increments the reference count of the primary token. |
| 9 | `PsGetContextThread` | Returns the thread object for the current thread. |
|10 | `create_process_object` (fix) | Fixes a subtle bug in process creation that caused a crash on some Windows versions. |
|11 | `SeLocateProcessImageName` (follow‑up) | Additional logic for locating image names. |
|11 | `KeCapturePersistentThreadState` | Captures the persistent state of a thread. |
|11 | `MmGetPhysicalMemoryRanges` | Returns physical memory ranges for a given process. |
|12 | `PsGetContextThread` | Returns the thread context (used by ACE for thread‑specific data). |
|12 | `PsGetProcessPeb` | Returns the Process Environment Block. |

All functions are implemented in **plain C** with no `#ifdef` guards, so they compile for any architecture supported by Wine.

### 4.3. NtDelayExecution QPC reimplementation

**File:** `dlls/ntdll/unix/sync.c`  

**Purpose:** Some games (including Endfield) perform **timing‑sensitive relative sleeps**. The original Wine implementation uses `NtQuerySystemTime`, which can be imprecise on macOS. dw‑proton replaces it with a **high‑resolution QueryPerformanceCounter (QPC) busy‑wait loop**.

**Key snippet**

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100 ns → µs */
        if (diff <= 0) break;
        tv.tv_sec  = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

- **Why QPC?** `QueryPerformanceCounter` gives nanosecond‑level resolution on x86_64 and is far more reliable than `NtQuerySystemTime` on macOS.  
- **Busy‑wait** – the loop repeatedly calls `select()` with a short timeout until the target time is reached. This avoids putting the thread to sleep (which would break timing‑sensitive checks).  

### 4.4. wintrust signature‑check bypass (historical, removed)

The original commit `b816be489` included a **wintrust bypass** that forced ACE to ignore the signature check on `winex11.drv` / `winewayland.drv`. This patch was **removed** between releases `11.0-1` and `11.0-2` and is **irrelevant on macOS** (CrossOver uses `winemac.drv`). Mentioned here for completeness.

---  

## How the patches fit into CrossOver on Apple Silicon

| Aspect | CrossOver (macOS) | dw‑proton relevance |
|--------|-------------------|---------------------|
| **Architecture** | x86_64 Wine under **Rosetta 2** (x86_64 → arm64). | The int3‑stub hack is compiled only for `__x86_64__`; the em‑backports are architecture‑agnostic. |
| **32‑bit support** | `win32on64` runs 32‑bit Windows code inside a 64‑bit process. | dw‑proton patches are **64‑bit only**; they do not affect 32‑bit code. |
| **Graphics stack** | D3DMetal (DX→Metal) → optional GPTK4 upgrade. | No direct impact; the patches affect only the Wine loader and kernel‑mode calls. |
| **Code signing / SIP** | SIP protects `/Applications` but **does not** block modifications to user‑installed apps like CrossOver. | The patches are applied to a **copied** Wine binary inside the patched CrossOver bundle, so SIP only cares about the final bundle’s signature (handled by `swap-into-crossover.sh`). |
| **SIP & quarantine** | SIP validates the bundle’s code signature; after stripping the signature and re‑signing ad‑hoc, the bundle loads. | No extra steps needed beyond the standard re‑signing process. |

### 5.1. Building the patched Wine

1. **Prerequisites** (see [04‑building‑crossover‑wine.md](04-building-crossover-wine.md)):  
  - CrossOver 26.3 (or newer) – the Wine base version must match the patches.  
  - Xcode Command Line Tools (`xcode-select --install`).  
  - Homebrew packages: `bison`, `mingw-w64`, `meson`, `pkg-config`, `flex`.  
  - Optional: `gcenx/wine/cx-llvm` (if `cx-llvm` is still available).  

2. **Build steps** (run inside a clean directory):  

   ```bash
   git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
   ./scripts/build-wine.sh all   # deps → fetch → configure → build
```bash

   *The script automatically applies the dw‑proton patches during the `apply` step.*

3. **Deploy into CrossOver** – the recommended script:

   ```bash
   ./scripts/swap-into-crossover.sh
```bash

   This script:

  - Copies the patched `wine64` binary into `CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin`.  
  - Swaps the three core modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`).  
  - Re‑signs the bundle (`codesign --force --sign -`) and removes quarantine attributes.  

4. **Verification** – launch the game and watch the logs:

   ```bash
   WINEDEBUG=+loaddll,+module,+ntoskrnl,+seh ./scripts/launch-endfield.sh
```bash

   Look for lines such as:

```text
   err:ntoskrnl:PsGetProcessImageFileName  No implementation for ntoskrnl.exe.PsGetProcessImageFileName
```text

   After the patches are applied, those warnings disappear and the game reaches the login screen.

---  

## Verification & debugging

### 5.1. Capture a failure log

Use the provided helper script:

```bash
./scripts/01-capture-failure.sh
```bash

It sets `WINEDEBUG` to a useful combination and writes a timestamped log to `~/endfield-debug/`.  

**Typical useful channels**

| Channel | What it shows |
|---------|---------------|
| `+loaddll` | Every module load (including `ntoskrnl.exe`). |
| `+seh` | Structured Exception Handling events (crashes, colliding unwind). |
| `+relay` | Full Wine relay trace (useful for seeing where the int3 hack is hit). |
| `+process` | Process creation / exit events. |

### 5.2. Expected log signatures

- **Success** – after the patches are applied you should see:

```text
  err:ntoskrnl:PsGetProcessImageFileName  No implementation for ntoskrnl.exe.PsGetProcessImageFileName
  ... (warnings disappear) ...
  info:ntoskrnl:PsGetProcessImageFileName  implementation found
```text

- **Failure** – you will see the same “No implementation …” warnings for the missing ntoskrnl exports, and eventually a `KeBugCheckEx 0x65636157` or a stack‑overflow loop in `EndfieldBase.dll`.

---  

## Common issues & troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle signature is broken (missing ad‑hoc signature or quarantine attribute). | Run `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app` then `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app`. |
| **Game crashes immediately after launch** | Patched `ntdll.so` missing the `@loader_path/../../../lib64` rpath → `cxcompatdb.so` fails to load → ACE cannot initialise. | Re‑run `swap-into-crossover.sh`; ensure the `install_name_tool` step is executed on `ntdll.so`. |
| **ACE “driver error 13”** | The int3‑stub hack not compiled (e.g., using a non‑x86_64 Wine build). | Ensure you are building the **x86_64** Wine (`arch -x86_64 bash` or use the pre‑built `cx-llvm` bottle). |
| **Game launches but shows a white screen** | Game is still defaulting to Vulkan/DX12; the launcher’s “Launch with DirectX 11” flag was not set. | Use `scripts/launch-endfield.sh` (adds `-force-d3d11`) or set the renderer in the Gryphline launcher. |
| **Wine crashes with “illegal instruction”** | The int3 hack is being executed on a non‑x86_64 Wine (e.g., native arm64). | Re‑build the Wine tree with `arch -x86_64` or use the pre‑built `cx-llvm` bottle. |
| **Bundle verification fails after signing** | The bundle still carries a `com.apple.provenance` xattr from a previous launch. | Delete the quarantine attribute (`xattr -drs com.apple.quarantine …`) before re‑signing, or rebuild the bundle from scratch. |

### 5.3. Debugging tips

- **Enable full Wine debug** (only for short runs):  

  ```bash
  WINEDEBUG=+loaddll,+module,+ntoskrnl,+seh,+relay ./scripts/launch-endfield.sh
```bash

- **Filter the log** to the relevant process:

  ```bash
  grep -i "Endfield" ~/endfield-debug/20260714-*/cxlog.txt
```bash

- **Check the patched module versions** – they should match the ones shipped with the CrossOver patch (hashes can be verified with `shasum`).  

---  

## FAQ

**Q1. Do I need to rebuild CrossOver itself?**  
No. dw‑proton only patches the **Wine** binary and its DLLs. You only need to rebuild the Wine tree (step 4) and then swap the binaries into a copy of CrossOver.

**Q2. Can I use the patches on a native arm64 CrossOver?**  
No. The int3‑stub hack is guarded by `#ifdef __x86_64__`. A native arm64 Wine would need a completely different anti‑cheat bypass (e.g., ARM‑specific syscall emulation) and is not part of dw‑proton.

**Q3. What if I want to keep the original CrossOver.app untouched?**  
Use `swap-into-crossover.sh` to create a **separate** `CrossOver_Endfield_Patch.app`. The original remains unchanged.

**Q4. Does the wintrust bypass still exist?**  
No. It was removed from dw‑proton after release `11.0-2`. CrossOver on macOS never needed it.

**Q5. Is there any risk of violating Apple’s SIP or Gatekeeper?**  
No. SIP only protects Apple‑preinstalled apps. After stripping the bundle’s signature and re‑signing ad‑hoc, the patched bundle loads normally. Ensure you **remove quarantine** (`xattr -drs …`) before the first launch.

---  

## References

- dw‑proton patch inventory – <https://dawn.wine/dawn-winery/wine-dwproton>  
- CrossOver build guide – <https://www.codeweavers.com/crossover/source>  
- Rosetta 2 documentation – <https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment>  
- Wine 11.0 release notes – <https://www.winehq.org/news/2026040301>  

---  

*End of documentation*
