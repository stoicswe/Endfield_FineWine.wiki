# dwproton_ace_patches

> **dwproton** (Dawn Winery) is the Linux Proton fork that provides the anti‑cheat (ACE) patches required for **Arknights: Endfield** to launch on Wine.  
> This page documents the exact patches that make Endfield’s anti‑cheat work under CrossOver on Apple Silicon, how they are applied, and what you need to know to integrate them into a custom‑built Wine.

---

## Overview

Arknights: Endfield uses **ACE (Anti‑Cheat Expert)**, a re‑branded version of **TenProtect (tpshell)**.  
ACE expects a Windows kernel driver (`ACE‑BASE.sys`) and a set of kernel‑mode functions in **`ntoskrnl.exe`** that stock Wine does not implement.  

The dw‑proton patches address three failure points:

| Failure point | dw‑proton patch | What it does |
|---------------|----------------|--------------|
| **tpshell anti‑cheat hook** (`KiUserApcDispatcher` / `KiUserCallbackDispatcher`) | **int3‑stub** (`dlls/kernel32/module.c`) | Returns a naked `int3` (`0xCC`) stub instead of the real dispatcher address, defeating ACE’s environment probe. |
| **Missing NT kernel functions** | **`ntoskrnl.exe` em‑backports** (`dlls/ntoskrnl.exe/*.c`, `*.spec`) | Implements the 17 kernel routines ACE calls (e.g., `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, `MmGetPhysicalMemoryRanges`, …). |
| **Timing‑sensitive relative waits** | **`NtDelayExecution` QPC reimplementation** (`dlls/ntdll/unix/sync.c`) | Uses `NtQueryPerformanceCounter` + busy‑`select()` instead of the default `NtQuerySystemTime`, satisfying ACE’s timing checks. |

These patches are **user‑space only** – they do **not** load a real kernel driver, so they can be applied to a custom‑built Wine without violating Apple’s System Integrity Protection (SIP).

---

## Patch Details

### 1. int3‑stub (`dlls/kernel32/module.c`)

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void) {
    static volatile int cache = -1;
    if (cache == -1) {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        WCHAR env[8];
        BOOL ret;
        if ((p = wcsrchr(name, '/'))) name = p + 1;
        if ((p = wcsrchr(name, '\\'))) name = p + 1;
        ret = ((!wcsicmp(name, L"Endfield.exe")) ||
               (!wcsicmp(name, L"EM-Win64-Shipping.exe"))) ||
              (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)) &&
               _wtoi(env) == 1);
        cache = ret;
    }
    return cache;
}

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

static void get_proc_address(const char *function) {
    if (needs_int3_hack() &&
        (strcmp(function, "KiUserApcDispatcher") == 0 ||
         strcmp(function, "KiUserCallbackDispatcher") == 0)) {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }
}

# endif

```python

- **Purpose** – Spoof `GetProcAddress` for the two `KiUser*` dispatcher symbols.  
- **Guard** – `#ifdef __x86_64__` ensures the code only compiles into an **x86_64** Wine build (the version used under Rosetta 2).  
- **Process gating** – matches `Endfield.exe` **or** `EM-Win64-Shipping.exe`, or the environment variable `PROTON_ENABLE_INT3_HACK=1`.  

> **Why it matters:** ACE resolves these dispatcher symbols to install hooks / detect a debugger. Returning a constant `int3` short‑circuits the hook without exposing real addresses, allowing the game to continue past the anti‑cheat check.

---

### 2. `ntoskrnl.exe` em‑backports (17 functions)

All 17 functions are listed in `dlls/ntoskrnl.exe/ntoskrnl.exe.spec` (release **11.0‑7**). They are plain C, **no `#ifdef __x86_64__`** – they compile for any architecture.

| # | Function | Description |
|---|----------|-------------|
| 0001 | `KeAcquireGuardedMutex` | Guarded mutex primitive used by ACE. |
| 0002 | `KeReleaseGuardedMutex` | Release counterpart. |
| 0003 | `PsGetProcessSessionId` | Retrieves the session ID of a process. |
| 0004 | `PsGetProcessCreateTimeQuadPart` | Returns the creation timestamp. |
| 0005 | `PsGetThreadProcess` | Returns the process handle for a thread. |
| 0006 | `KeRegisterBugCheckCallback` | Register a bug‑check callback (stub). |
| 0007 | `KeRegisterBugCheckReasonCallback` | Register a bug‑check reason callback (stub). |
| 0008 | `KeDeregisterBugCheckReasonCallback` | Deregister callback (stub). |
| 0009 | `MmGetVirtualForPhysical` | Map a physical page to virtual address (semi‑stub). |
| 0010 | `PsGetProcessImageFileName` | Get the executable name of a process. |
| 0011 | `SeLocateProcessImageName` | Locate the image name in the process’s security descriptor. |
| 0012 | `PsReferencePrimaryToken` | Reference the primary token of a process. |
| 0013 | `PsGetContextThread` | Get the thread context (no arch guard). |
| 0014 | `create_process_object` fix | Patch in `ntoskrnl.c` to correctly handle process object creation. |
| 0015 | `SeLocateProcessImageName` follow‑up fix | Additional fix for image‑name location. |
| 0016 | `KeCapturePersistentThreadState` | Stub for thread state capture. |
| 0017 | `MmGetPhysicalMemoryRanges` | Return physical memory ranges (implemented). |
| 0018 | `PsGetProcessPeb` | Return the Process Environment Block (implemented). |

- **Source** – The implementations live in `dlls/ntoskrnl.exe/ntoskrnl.c` (and a few helper files).  
- **Why needed:** ACE’s kernel driver (`ACE‑BASE.sys`) calls these functions; without them the driver aborts with “unimplemented function … aborting”.

---

### 3. `NtDelayExecution` via QPC (`dlls/ntdll/unix/sync.c`)

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec  = diff / 1000000;
        tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```sql

- **Purpose** – Replace the default `NtQuerySystemTime`‑based relative wait with a high‑resolution `NtQueryPerformanceCounter` loop.  
- **Benefit** – Satisfies ACE’s timing‑sensitive checks that rely on sub‑millisecond precision.  

> **Note:** The busy‑wait uses `select()` with a zero‑timeout to yield the CPU while still polling the QPC.

---

### 4. Historical wintrust bypass (removed)

The original dw‑proton commit **`b816be489`** included a wintrust signature‑check bypass that forced `err = 0` when ACE inspected `winex11.drv` or `winewayland.drv`.  

- **Status:** **Removed** from the current tree (verified in `11.0‑7`).  
- **macOS relevance:** CrossOver uses `winemac.drv`, not `winex11.drv`/`winewayland.drv`, so the patch is irrelevant on macOS.  

---

## Integration with CrossOver

### 1. Build a minimal 64‑bit‑only Wine

```bash
git clone <your-fork-url> Endfield_FineWine
cd Endfield_FineWine

# Build dependencies (Homebrew)

brew install bison gcenx/wine/cx-llvm flex mingw-w64 pkg-config \
             freetype gnutls molten-vk sdl2

# Build the Wine tree (x86_64 under Rosetta)

./scripts/build-wine.sh all   # deps → fetch → configure → build
```bash

*The build produces `wine64` (64‑bit) and `wine32on64` (32‑bit on 64‑bit) binaries. Endfield is 64‑bit only, so we only need the `wine64` output.*

### 2. Deploy the patched modules into a copy of CrossOver

```bash

# 1️⃣ Copy the original CrossOver.app (must be 26.3)

cp -a /Applications/CrossOver.app /Applications/CrossOver_Endfield_Patch.app

# 2️⃣ Swap the three patched modules

for f in x86_64-unix/ntdll.so \
         x86_64-windows/kernel32.dll \
         x86_64-windows/ntoskrnl.exe; do
    mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
    cp "$BUILD/wine/$f" "$CXR/lib/wine/$f"
done

# 3️⃣ Add the required rpath so cxcompatdb can find libgnutls.30.dylib

install_name_tool -add_rpath "@loader_path/../../../lib64" \
    "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# 4️⃣ Re‑sign the whole bundle (ad‑hoc signature)

xattr -drs com.apple.quarantine /Applications/CrossOver_Endfield_Patch.app
xattr -rd  com.apple.FinderInfo  /Applications/CrossOver_Endfield_Patch.app
codesign --force --sign - --preserve-metadata=entitlements \
    /Applications/CrossOver_Endfield_Patch.app
codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app
```bash

*All three modules (`ntdll.so`, `kernel32.dll`, `ntoskrnl.exe`) are now loaded by CrossOver, giving Endfield the anti‑cheat fixes it needs.*

### 3. Create the bottle and install the game

```bash
./scripts/create-bottle.sh   # creates a Windows‑11 64‑bit bottle named "Arknights Endfield"

# The script sets CX_GRAPHICS_BACKEND=d3dmetal, DLSS=on, MSync=on, etc.

```bash

Then install the Gryphline launcher into the bottle (via CrossOver GUI or CLI) and launch the game.

---

## Verifying the Patches

1. **Check that the patched modules are present**  

   ```bash
   ls -l /Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/lib/wine/

# Should show ntdll.so, kernel32.dll, ntoskrnl.exe with recent timestamps.

```bash

2. **Run with debug logging**  

   ```bash
   DEBUG=light ./scripts/launch-endfield.sh

# Look for lines like:

# "set_graphics_backend using d3dmetal as the graphics backend"

# "ACE-BASE64.dll loaded successfully"

```text

3. **Confirm ACE loads** – the login screen should appear; no “driver error 13” messages.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| **“CrossOver_Endfield_Patch is damaged and can’t be opened”** | Bundle seal broken (missing `com.apple.quarantine` removal or incomplete `codesign`). | Re‑run the **swap‑into‑crossover.sh** script; it re‑seals the bundle correctly. |
| **White / blank screen after a game update** | Game forced the renderer back to Vulkan/DX12. | Launch with **“Launch with DirectX 11”** (dropdown next to Start) or add `-force-d3d11` to the command line. |
| **Vulkan black screen after FPS/V‑Sync change** | Stock MoltenVK 1.2.10 swapchain bug. | Install **MoltenVK 1.4.2+** (the patched version is installed automatically by `swap-into-crossover.sh`). |
| **`unityplayer.dll` “missing or corrupt” (error 1114)** | Graphics DLLs were swapped incorrectly (e.g., using `apple_gptk` DLLs as defaults). | Restore the original `d3d11/d3d12/dxgi.dll` files from a clean CrossOver copy; do **not** replace them with the GPTK copies. |
| **High CPU usage, freeze after teleporting** | Memory‑pressure freeze (16 GB Macs). | Close background apps, enable **MSync** in the bottle settings, or lower texture quality. |
| **`+relay` shows no `KiUser*Dispatcher` calls** | Direct `Endfield.exe` launch may skip the tpshell stage. | Use the **Gryphline launcher** (it forces the full launch path) or run with `+relay,+seh,+virtual` to capture the full trace. |

---

## Related Documentation

| Topic | Link |
|-------|------|
| **ACE Anti‑Cheat & Endfield internals** | [01‑ace-anticheat-and-endfield.md](01-ace-anticheat-and-endfield.md) |
| **dw‑proton ACE patch inventory** | [02‑dwproton-ace-patches.md](02-dwproton-ace-patches.md) |
| **CrossOver Wine architecture** | [03‑crossover-wine-architecture.md](03-crossover-wine-architecture.md) |
| **Building CrossOver Wine from source** | [04‑building-crossover-wine.md](04-building-crossover-wine.md) |
| **Swapping modules into CrossOver** | [05‑swapping-into-crossover.md](05-swapping-into-crossover.md) |
| **Stage 1 protector fault investigation** | [12‑stage1-protector-fault.md](12-stage1-protector-fault.md) |
| **Working solution (full end‑to‑end)** | [13‑working-solution.md](13-working-solution.md) |
| **Performance on 16 GB Macs** | [14‑performance-on-16gb-macs.md](14-performance-on-16gb-macs.md) |
| **Linux vs. macOS failure comparison** | [11‑linux-vs-macos-comparison.md](11-linux-vs-macos-comparison.md) |
| **Implementation roadmap** | [09‑implementation-roadmap.md](09-implementation-roadmap.md) |
| **Full references & source list** | [references.md](references.md) |

---

### Quick checklist for a fresh install

1. **Build** the patched Wine (`./scripts/build-wine.sh all`).  
2. **Swap** the three modules into a copy of `CrossOver.app` and **re‑sign** the bundle.  
3. **Create** the “Arknights Endfield” bottle (`./scripts/create-bottle.sh`).  
4. **Launch** via the Gryphline launcher → **“Launch with DirectX 11”**.  
5. **Enjoy** – the game should reach the login screen and be playable.

If any step fails, consult the **troubleshooting** table above or the linked docs for deeper diagnostics.
