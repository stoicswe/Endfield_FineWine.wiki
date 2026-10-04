# Spoofing & Detection

> **Section:** Engineering Reference  
> **Status:** Research + implementation notes  
> **Scope:** How Arknights: Endfield's anti-cheat (ACE) detects Wine/macOS, and what spoofing/detection-avoidance measures this project applies or recommends.

---

## 1. Overview

Running Arknights: Endfield on macOS under CrossOver requires surviving two layers of anti-cheat detection:

1. **VMProtect / TenProtect ("tpshell")** — the protector layer in `EndfieldBase.dll` that performs anti-debug and environment probing.
2. **ACE (Anti-Cheat Expert)** — Tencent's anti-cheat, which includes a kernel-mode component (`ACE-BASE.sys`) and user-mode components (`ACE-Service64.exe`, `ACE-Setup64.exe`).

This page documents:

- What ACE/TenProtect probe for.
- What Wine/CrossOver exposes that can be detected.
- What spoofing measures this project applies (Rosetta 2 signal fixes, `ntoskrnl.exe` backports, int3 dispatcher spoof).
- What user-space spoofs are available (OS version, `HideWineExports`).
- What is **not** done (no kernel driver loading, no DRM circumvention).

For the full patch-level inventory of the ACE fixes, see [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md). For the working solution summary, see [13-working-solution.md](project-information/13-working-solution.md).

---

## 2. What ACE / TenProtect Detects

### 2.1 Wine-specific fingerprints

Wine exposes several telltale signs that anti-cheat systems can detect:

| Fingerprint | Description |
|---|---|
| **Wine exports** | `ntdll.dll` exports like `wine_get_version`, `wine_server_call`, `wine_nt_to_unix_file_name`. |
| **`HKCU\Software\Wine` registry key** | Present in every Wine prefix. |
| **`Z:` drive** | Maps to the Unix root (`/`), a dead giveaway. |
| **Process name patterns** | `wineserver`, `wineloader`, `wine64-preloader`. |
| **CPUID vendor string** | Under Rosetta 2, reports `GenuineIntel` but with `VirtualApple` in the brand string. |
| **Missing AVX-512** | Rosetta 2 does not support AVX-512 instructions. |

### 2.2 ACE-specific checks

ACE performs several checks relevant to Wine environments:

- **Kernel driver presence**: `ACE-BASE.sys` is loaded on native Windows. Under Wine, this cannot be loaded, so ACE must fall back to a user-mode path.
- **Timing checks**: ACE is sensitive to sleep granularity and timing. Stock Wine's `NtDelayExecution` can fail these checks.
- **Dispatcher probing**: ACE resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to detect hooking/debugging.
- **Environment variables**: ACE may check for `WINEDEBUG`, `WINEDLLOVERRIDES`, or other Wine-specific env vars.

---

## 3. Spoofing Measures Applied by This Project

### 3.1 Rosetta 2 Signal Handling Fixes (Stage 1)

**File:** `dlls/ntdll/unix/signal_x86_64.c`

Two novel fixes address Rosetta 2 bugs in CPU exception delivery:

#### Bug 1: Multi-byte NOP faults (`0F 1F`)

VMProtect emits `0F 1F` NOPs pervasively. Under Rosetta 2, some forms raise an illegal-instruction fault.

**Fix:** Decode the NOP length and skip it (zero side effects).

```c
// In handle_cet_nop(), add case for 0x1F:
case 0x1F:
    // Decode multi-byte NOP (modrm + SIB + displacement)
    // and advance RIP past the instruction
    break;
```text

#### Bug 2: Privileged instruction misclassification (`mov cr3`)

ACE's kernel driver reads `CR3` as an anti-VM probe. On Linux, this causes `#GP` → `EXCEPTION_PRIV_INSTRUCTION`. Under Rosetta 2, it arrives as an invalid-opcode fault → `EXCEPTION_ILLEGAL_INSTRUCTION`.

**Fix:** Deliver `EXCEPTION_PRIV_INSTRUCTION` on the Rosetta path.

```c
// In segv_handler(), before defaulting to EXCEPTION_ILLEGAL_INSTRUCTION:
if (is_privileged_instr(faulting_opcode)) {
    exception = EXCEPTION_PRIV_INSTRUCTION;
}
```javascript

### 3.2 ntoskrnl.exe Em-Backports (Stage 2)

**Origin:** Ported from dw-proton (Dawn Winery).

ACE's user-mode component calls into `ntoskrnl.exe` functions that stock Wine does not implement. This project backports 17 functions:

| Function | Purpose |
|---|---|
| `KeAcquireGuardedMutex` | Guarded mutex primitive |
| `PsGetProcessSessionId` | Process session metadata |
| `PsGetProcessImageFileName` | Process image name |
| `PsReferencePrimaryToken` | Token access |
| `MmGetPhysicalMemoryRanges` | Memory layout info |
| `KeRegisterBugCheckCallback` | Bug check callbacks |
| `MmGetVirtualForPhysical` | Memory translation |
| `PsGetContextThread` | Thread context |
| `KeCapturePersistentThreadState` | Thread state capture |

### 3.3 KiUser*Dispatcher int3 Spoof

**File:** `dlls/kernel32/module.c`

tpshell (TenProtect shell) hooks `KiUserApcDispatcher` and `KiUserCallbackDispatcher` to detect debugger presence. The patch returns an `int3` stub instead of the real address.

```c

# ifdef __x86_64__

static void __attribute__((naked)) int3_stub(void) {
    asm("int3\nint3\nint3\nint3");
}

// In get_proc_address():
if (needs_int3_hack() &&
    (strcmp(function, "KiUserApcDispatcher") == 0 ||
     strcmp(function, "KiUserCallbackDispatcher") == 0)) {
    return (FARPROC)&int3_stub;
}

# endif

```html

### 3.4 NtDelayExecution via QPC Timing

**File:** `dlls/ntdll/unix/sync.c`

Replaces relative waits with high-resolution QueryPerformanceCounter spin loops to avoid anti-cheat timing timeouts.

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter(&now, NULL);
    when += now.QuadPart;
    for (;;) {
        NtQueryPerformanceCounter(&now, NULL);
        diff = (when - now.QuadPart + 9) / 10;
        if (diff <= 0) break;
        // select() or busy-wait until target
    }
}
```sql

---

## 4. User-Space Spoofing Options

These require **no rebuild** and can be tried as cheap mitigations:

### 4.1 OS Version Spoofing

Set the bottle to report a plausible Windows version:

```bash

# Via winecfg GUI:

# Applications → Windows Version → Windows 10 or Windows 11

# Or via registry:

wine reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" \
  /v Version /d "win10" /f
```bash

### 4.2 Hide Wine Exports

Hide Wine-specific exports from `GetProcAddress`:

```bash

# Enable HideWineExports:

wine reg add "HKCU\\Software\\Wine" /v HideWineExports /d Y /f

# Or per-app:

wine reg add "HKCU\\Software\\Wine\\AppDefaults\\Endfield.exe" \
  /v HideWineExports /d Y /f
```bash

### 4.3 Environment Variable Cleanup

Remove Wine-specific environment variables before launching:

```bash

# Unset common Wine env vars

unset WINEDEBUG WINEDLLOVERRIDES WINEDLLOVERRIDES
unset CX_LOG CX_BOTTLE CX_ROOT

# Launch the game

/Applications/CrossOver_Endfield_Patch.app/Contents/SharedSupport/CrossOver/bin/wine \
  --bottle "Arknights Endfield" \
  "C:/Program Files/GRYPHLINK/games/Arknights Endfield/Endfield.exe" -force-d3d11
```text

---

## 5. What Is NOT Done (And Why)

### 5.1 No Kernel Driver Loading

Wine cannot load real Windows kernel drivers. This project does **not** attempt to emulate `ACE-BASE.sys` beyond the user-mode `ntoskrnl.exe` backports. If ACE hard-requires the kernel driver, the game will not launch — this is a fundamental Wine limitation.

### 5.2 No DRM Circumvention

This project does **not** bypass anti-cheat. It adjusts the Wine environment to allow ACE's services to run uninterrupted, the same way Valve's Proton works on Linux. No game logic is modified, no in-game advantage is provided.

### 5.3 No Signature Verification Bypass

Unlike some Proton forks, this project does **not** include a wintrust signature-check bypass. The historical dw-proton wintrust patch (which hid `winex11.drv`/`winewayland.drv` from ACE) was removed upstream and is macOS-irrelevant (CrossOver uses `winemac.drv`).

---

## 6. Detection Surface Analysis

### 6.1 Rosetta 2 Detection Vectors

| Vector | Status | Mitigation |
|---|---|---|
| CPUID brand string (`VirtualApple`) | ✅ Detectable | No reliable mitigation under Rosetta 2 |
| Missing AVX-512 | ✅ Detectable | macOS 15+ adds AVX/AVX2; AVX-512 still unsupported |
| `sysctl.proc_translated == 1` | macOS syscall (not reachable by Windows code) | N/A |
| Memory ordering side channels | Theoretical | No evidence ACE uses these |

### 6.2 Wine Detection Vectors

| Vector | Status | Mitigation |
|---|---|---|
| Wine exports (`wine_get_version`, etc.) | ✅ Detectable | `HideWineExports` registry key |
| `HKCU\Software\Wine` registry key | ✅ Detectable | No reliable mitigation |
| `Z:` drive mapping | ✅ Detectable | No reliable mitigation |
| Process names (`wineserver`, etc.) | ✅ Detectable | No reliable mitigation |

### 6.3 ACE-Specific Detection

| Check | Status | Mitigation |
|---|---|---|
| `KiUser*Dispatcher` resolution | ✅ Intercepted | int3 stub spoof (applied) |
| `ntoskrnl.exe` function calls | ✅ Intercepted | 17 em-backports (applied) |
| Timing checks | ✅ Intercepted | QPC-based `NtDelayExecution` (applied) |
| Kernel driver presence | ❌ Cannot load | No mitigation possible |

---

## 7. Testing Spoofing Effectiveness

### 7.1 Capture Debug Logs

Use the project's failure capture script:

```bash

# Full debug log

DEBUG=1 ./scripts/launch-endfield.sh

# Light debug (Wine errors only)

DEBUG=light ./scripts/launch-endfield.sh
```bash

### 7.2 Check for Detection Signatures

Look for these patterns in logs:

```bash

# Wine exports being resolved

grep -i "wine_get_version\|wine_server_call" ~/endfield-debug/*/cxlog.txt

# ACE kernel driver attempts

grep -i "ACE-BASE\|ntoskrnl" ~/endfield-debug/*/cxlog.txt

# KiUser dispatcher resolution

grep -i "KiUserApcDispatcher\|KiUserCallbackDispatcher" ~/endfield-debug/*/cxlog.txt

# Unimplemented function aborts

grep "unimplemented function" ~/endfield-debug/*/cxlog.txt
```javascript

### 7.3 Verify Spoofing Applied

```bash

# Check OS version spoof

wine reg query "HKLM\\Software\\Microsoft\\Windows NT\\CurrentVersion" /v ProductName

# Check HideWineExports

wine reg query "HKCU\\Software\\Wine" /v HideWineExports

# Check graphics backend

grep "using.*as the graphics backend" ~/endfield-debug/*/cxlog.txt
```text

---

## 8. Troubleshooting Detection Issues

### 8.1 ACE "driver error 13" Returns

**Cause:** The patched `ntdll.so`/`ntoskrnl.exe` aren't loading.

**Fix:**
1. Verify you launched the **patched** app (`CrossOver_Endfield_Patch.app`), not stock CrossOver.
2. Check the swap paths in [installation.md](installation.md).
3. Verify the bundle signature: `codesign --verify --deep --strict /Applications/CrossOver_Endfield_Patch.app`

### 8.2 "Unimplemented function ntoskrnl.exe" Abort

**Cause:** A missing `ntoskrnl.exe` backport.

**Fix:**
1. Check the function name in the error message.
2. Verify it's in the [em-backports list](02-dwproton-ace-patches.md).
3. If not, add it to `patches/stage2-dwproton/`.

### 8.3 Game Crashes Before ACE Loads

**Cause:** The VMProtect/tpshell protector fault (stage 1).

**Fix:** This is the `0x6CD268` execute-fault loop. See [12-stage1-protector-fault.md](project-information/12-stage1-protector-fault.md) for the root cause and fix (the `0F 1F` NOP-skip in `signal_x86_64.c`).

---

## 9. Related Documentation

- [01-ace-anticheat-and-endfield.md](project-information/01-ace-anticheat-and-endfield.md) — ACE architecture and Endfield specifics
- [02-dwproton-ace-patches.md](project-information/02-dwproton-ace-patches.md) — Full patch-level inventory
- [07-rosetta-and-windows-spoofing.md](project-information/07-rosetta-and-windows-spoofing.md) — Rosetta 2 detection surface and spoofing levers
- [13-working-solution.md](project-information/13-working-solution.md) — The complete working solution
- [troubleshooting.md](troubleshooting.md) — Common failures and fixes
- [installation.md](installation.md) — Full installation guide

---

## 10. Legal & Ethical Notes

- This project does **not** bypass anti-cheat. It adjusts the Wine environment to allow ACE's services to run, the same way Valve's Proton works on Linux.
- Running the game in an unsupported configuration may violate its Terms of Service. That risk is yours.
- Not affiliated with Gryphline/Hypergryph, Tencent, CodeWeavers, or Apple.
- See [LICENSE](LICENSE) for licensing details.
