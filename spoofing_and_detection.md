# Spoofing and Detection

## Overview

This document covers the **environment spoofing and detection techniques** required to run **Arknights: Endfield** on Apple Silicon macOS through a custom-patched CrossOver Wine. The game’s anti‑cheat (ACE) and its TenProtect/VMProtect protector perform extensive environment checks to detect Wine, Rosetta 2, and other “non‑native” execution contexts. Without spoofing these fingerprints, ACE will force‑quit the launcher or abort the game with unimplemented‑function errors.

The techniques described here are **free levers** (no rebuild) and **patched‑Wine levers** (requires building the custom Wine). They are ordered from cheapest to most involved, following the project’s de‑risking roadmap.

---

## 1. Why Spoofing Is Needed

| Layer | What ACE / the protector checks | Why it fails on macOS Wine |
|-------|--------------------------------|----------------------------|
| **OS version** | `RtlGetVersion` → `CurrentVersion`, `CurrentBuild`, `ProductName` | Wine defaults to a Windows 10/11 build that may not match the exact build ACE expects. |
| **Wine exports** | Presence of `wine_get_version`, `wine_server_call`, `__wine_*` symbols in `ntdll.dll`/`kernel32.dll` | Real Windows never exports these; their presence is a reliable Wine fingerprint. |
| **Registry tells** | `HKCU\Software\Wine` key, `Z:` drive mapping, `HideWineExports` flag | ACE can enumerate these to confirm a Wine prefix. |
| **Rosetta 2 surface** | CPUID brand string (`VirtualApple`), AVX/AVX‑512 support, `sysctl.proc_translated` | Rosetta translates x86_64 → arm64; ACE may treat this as a VM or sandbox. |
| **Anti‑tamp‑er (tpshell)** | `EndfieldBase.dll`’s anti‑debug / environment probes (`NtQueryInformationProcess` classes 0x07/0x1a/0x22) | The protector’s own SEH handler collides with Wine’s unwind logic, causing a fatal loop. |
| **ACE kernel driver** | `ACE-BASE.sys` driver load, `KeAcquireGuardedMutex`, `PsGetProcessImageFileName`, etc. | Wine lacks these ntoskrnl exports; dw‑proton’s em‑backports stub them. |
| **Timing / QPC** | ACE’s relative waits (`NtDelayExecution`) | Rosetta 2 + MSync can perturb timing; dw‑proton reimplements waits with `QueryPerformanceCounter`. |

> **Bottom line:** The *first* blocker you hit on macOS is the **protector loop** (stage‑1). The *second* blocker (after the protector runs) is the **missing ntoskrnl exports** and **timing checks** that dw‑proton fixes. This document covers both free levers and the patched‑Wine levers.

---

## 2. Free Lever: Windows / OS Spoofing

### 2.1 Set the Windows Version in the Bottle

CrossOver’s `winecfg` writes the `HKLM\Software\Microsoft\Windows NT\CurrentVersion` values that ACE reads via `RtlGetVersion`.

```bash

# Open the bottle\'s winecfg GUI (recommended)

open /Applications/CrossOver_Endfield_Patch.app

# In the bottle: Tools → Configure → Advanced → Windows Version

# Choose "Windows 11 Pro" (or "Windows 10 Pro") → Apply

```bash

**Command‑line alternative** (using the bottle\'s `wine` binary):

```bash
CXBIN="/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver"
"$CXBIN/bin/wine" --bottle "Arknights Endfield" winecfg

# In the GUI, set Windows Version → Apply

```bash

**Why it matters:** ACE may reject builds it considers “unsupported” (e.g., a Wine‑generated build number). Setting a real‑looking build (19045 for Win10, 22000 for Win11) is the cheapest first step.

### 2.2 Hide Wine Exports

CrossOver ships the **`HideWineExports`** flag from wine‑staging. If CrossOver’s Wine includes it, you can enable it per‑bottle or per‑app:

```bash

# Per‑bottle (affects all apps)

"$CXBIN/bin/wine" --bottle "Arknights Endfield" \
  reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# Per‑app (more precise)

"$CXBIN/bin/wine" --bottle "Arknights Endfield" \
  reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" /v HideWineExports /d Y /f
```bash

**Verification:** After enabling, launch the game and check `Player.log` for `err:winediag:wine_get_version` or `wine_get_build_id` messages. They should disappear.

> **Note:** dw‑proton does **not** hide Wine exports on Linux; whether macOS needs this is an empirical question (milestone 2). Try it after OS spoofing.

### 2.3 Registry “Wine” Key

The mere presence of `HKCU\Software\Wine` is a tell. If you suspect ACE enumerates it, you can delete the key **inside the bottle** (but note that CrossOver uses it for its own settings). Safer to leave it; the `HideWineExports` flag is the primary lever.

---

## 3. Rosetta 2 Detection Surface

Rosetta 2 adds its own fingerprints that ACE could theoretically use. Most are **non‑issue**, but two are concrete:

| Tell | How to detect | Mitigation |
|------|---------------|------------|
| **CPUID brand string = `VirtualApple`** | `sysctl machdep.cpu.brand_string` (macOS) → `VirtualApple @ …` | No free lever; this is a hardware fact. ACE would have to read CPUID leaves `0x80000002‑0x80000004` from Wine’s x86_64 process. |
| **AVX / AVX‑512 support** | `cpuid` leaf `0x1` → `AVX` bit (macOS 15+ supports AVX2, AVX‑512 still unsupported) | No free lever; you can only avoid AVX‑512‑heavy code. |

**Practical impact:** The **real blocker** on macOS is **not** Rosetta detection; it’s the **protector loop** (stage‑1). The two Rosetta fixes in `dlls/ntdll/unix/signal_x86_64.c` (`0F 1F` NOP‑skip and privileged‑instruction handling) are **patched‑Wine levers** that solve a *different* class of VMProtect/TenProtect failures (WineHQ Bug 45083). They are **required** for Endfield to even reach ACE.

---

## 4. Anti‑Cheat Specific Spoofs (Patched‑Wine Levers)

These are the **dw‑proton patches** that must be ported to CrossOver’s Wine. They are **x86_64‑only** (compiled under `#ifdef __x86_64__`), so they only apply to the DIY x86_64 build under Rosetta 2.

### 4.1 `KiUser*Dispatcher` Int3 Spoof

**Purpose:** ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to install hooks / probe the environment. Returning a naked `int3` (`0xCC`) defeats that probe.

**Files to patch:**

| File | Location in CrossOver Wine tree | Patch type |
|------|--------------------------------|------------|
| `dlls/kernel32/module.c` | `.../CrossOver/lib/wine/x86_64-windows/kernel32.dll` | `get_proc_address()` branch |
| `dlls/kernel32/module.c` | same | `needs_int3_hack()` gate (process‑name + env var) |

**Current dw‑proton source (verbatim, from `11.0‑7`):**

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    static volatile int cache = -1;
    if (cache == -1) {
        const WCHAR *p, *name = NtCurrentTeb()->Peb->ProcessParameters->ImagePathName.Buffer;
        if ((p = wcsrchr(name, '/')) ) name = p + 1;
        if ((p = wcsrchr(name, '\\')) ) name = p + 1;
        cache = (!wcsicmp(name, L"Endfield.exe")) ||
                (!wcsicmp(name, L"EM-Win64-Shipping.exe"));
        WCHAR env[8];
        if (GetEnvironmentVariableW(L"PROTON_ENABLE_INT3_HACK", env, ARRAY_SIZE(env)))
            if (_wtoi(env) == 1) cache = TRUE;
    }
    return cache;
}
static void __attribute__((naked)) int3_stub(void) { asm("int3\nint3\nint3\nint3\n"); }

# endif

/* In get_proc_address(): */

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 ||
         strcmp(function,"KiUserCallbackDispatcher")==0)) {
        FIXME("HACK: returning int3 stub instead of %s\n", function);
        return (FARPROC)&int3_stub;
    }

# endif

```text

**How to apply:** Diff the `dawn-winery/wine-dwproton` `base` branch against CrossOver’s `winecx` tree, or apply the four patches manually (see [02](02-dwproton-ace-patches.md) for exact line numbers).

### 4.2 `NtDelayExecution` QPC Reimplementation

**Purpose:** ACE uses relative waits (`NtDelayExecution` with a negative `QuadPart`). Wine’s default implementation uses `NtDelayExecution` → `NtQuerySystemTime`, which is not precise enough for ACE’s timing checks.

**File:** `dlls/ntdll/unix/sync.c`

**Patch (verbatim from dw‑proton):**

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select(0, NULL, NULL, NULL, &tv) != -1) break;
    }
}
```javascript

**Why it matters on macOS:** Rosetta 2 + MSync can perturb timing; this busy‑wait with `select()` is more deterministic than the default kernel wait.

### 4.3 `ntoskrnl.exe` Em‑Backports

**Purpose:** ACE calls dozens of kernel functions that Wine leaves unimplemented (`PsGetProcessImageFileName`, `KeAcquireGuardedMutex`, `MmGetPhysicalMemoryRanges`, etc.). dw‑proton implements them as stubs (or minimal implementations).

**Files:** `dlls/ntoskrnl.exe/ntoskrnl.c`, `dlls/ntoskrnl.exe/ntoskrnl.exe.spec`, `dlls/ntoskrnl.exe/_private.h`, `dlls/ntoskrnl.exe/sync.c`

**How many:** 18 confirmed functions (see [02](02-dwproton-ace-patches.md) for the full list). The most critical for Endfield is `PsGetProcessImageFileName` (the documented WineHQ bug 59411 abort).

**Porting note:** These are **portable C** (no `#ifdef __x86_64__`), so they apply to both x86_64 and arm64 Wine builds. However, they must be merged into CrossOver’s `ntoskrnl.exe` module, which may have a different structure.

### 4.4 Rosetta‑Specific Fixes (Stage‑1)

Two **macOS‑specific** fixes that are **not** in dw‑proton but are required for Endfield to even reach ACE:

| Fix | File | What it does |
|------|------|--------------|
| `0F 1F` NOP‑skip | `dlls/ntdll/unix/signal_x86_64.c` | Rosetta raises `EXCEPTION_ILLEGAL_INSTRUCTION` on multi‑byte NOPs (`0F 1F /0`). The fix decodes the NOP length and advances `RIP` past it. |
| Privileged‑instruction (`mov rbx, cr3`) → `EXCEPTION_PRIV_INSTRUCTION` | `dlls/ntdll/unix/signal_x86_64.c` | ACE’s driver reads `mov rbx, cr3` as an anti‑VM probe. Under Rosetta it arrives as an invalid‑opcode fault; the fix calls Wine’s `is_privileged_instr()` and delivers the correct exception. |

These are the **two novel discoveries** that made the project work (see [13](13-working-solution.md)). They are **general CrossOver‑on‑Apple‑Silicon bugs** and should be upstreamed to CodeWeavers.

---

## 5. Practical Implementation Steps

### 5.1 Build the Custom Wine (if you haven’t already)

```bash
git clone <your-fork-url> Endfield_FineWine && cd Endfield_FineWine
./scripts/build-wine.sh all   # deps → fetch → apply patches → configure → build
```bash

*If you already have a working patched Wine, skip to step 2.*

### 5.2 Deploy the Patched Modules into CrossOver

```bash
./scripts/swap-into-crossover.sh   # automated; re‑signs the bundle
```bash

**Manual alternative** (for auditing):

```bash
APP="/Applications/CrossOver_Endfield_Patch.app"
CXR="$APP/Contents/SharedSupport/CrossOver"
B="$PWD/build/wine-build64"

# Backup originals

for f in x86_64-unix/ntdll.so x86_64-windows/kernel32.dll x86_64-windows/ntoskrnl.exe; do
  mv "$CXR/lib/wine/$f" "$CXR/lib/wine/$f.cxorig"
done

# Copy patched modules

cp "$B/dlls/ntdll/ntdll.so"                           "$CXR/lib/wine/x86_64-unix/ntdll.so"
cp "$B/dlls/kernel32/x86_64-windows/kernel32.dll"     "$CXR/lib/wine/x86_64-windows/kernel32.dll"
cp "$B/dlls/ntoskrnl.exe/x86_64-windows/ntoskrnl.exe" "$CXR/lib/wine/x86_64-windows/ntoskrnl.exe"

# ntdll.so needs rpath for cxcompatdb → gnutls → D3DMetal

install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"
codesign --force --sign - "$CXR/lib/wine/x86_64-unix/ntdll.so"

# Re‑seal the outer bundle

xattr -drs com.apple.quarantine "$APP"
xattr -rd com.apple.FinderInfo "$APP"
codesign --force --sign - --preserve-metadata=entitlements "$APP"
codesign --verify --deep --strict "$APP" && echo "patched app verifies"
```bash

### 5.3 Create the Bottle (if you haven’t)

```bash
./scripts/create-bottle.sh   # "Arknights Endfield": Windows 11 64‑bit, D3DMetal + DLSS + MSync
```bash

### 5.4 Install the Game

1. Download the **Gryphline launcher** (`GRYPHLINK_<version>.exe`) from `https://endfield.gryphline.com
