# dw-proton ACE Patches

> **Section:** How It Works
> **Applies to:** FineWine 1.2.x · CrossOver 26.3 (Wine 11.0) · Apple Silicon
> **Related:** [Technical Architecture](technical.md) · [ACE Anti-Cheat & Endfield](01-ace-anticheat-and-endfield.md) · [The Working Solution](13-working-solution.md) · [ACE-CORE Regression](14-ace-core-regression.md)

This page explains the **dw-proton anti-cheat patch set** — the group of Wine modifications, ported from the Linux [dw-proton (Dawn Winery)](https://dawn.wine/) project, that let Arknights: Endfield's **ACE (Anti-Cheat Expert)** run uninterrupted under CrossOver on macOS. These patches are the "stage 2" of the FineWine solution: they take over once the [two Rosetta 2 signal-handling fixes](technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes) have cleared the VMProtect/TenProtect protector layer.

The patches do **not** bypass or disable ACE. They make Wine's emulated Windows kernel present enough of a compatible surface that ACE's own initialization path completes — the same category of compatibility work as Valve's Proton on Linux.

---

## Why ACE blocks Endfield on Wine

ACE is Tencent's anti-cheat (a rebrand of TenProtect, "TP"). It ships a real Windows **kernel driver** (`ACE-BASE.sys`) plus **user-mode** components (`ACE-Base64.dll`, `ACE-Service64.exe`, `ACE-Setup64.exe`). Wine cannot load a real Windows kernel driver, but Endfield's live ACE takes a **user-mode-capable path** — which is why it can run under a compatibility layer at all.

That user-mode code still does three things stock Wine does not survive:

1. **Calls `ntoskrnl.exe` kernel exports** that stock Wine leaves unimplemented → `wine: Call … to unimplemented function ntoskrnl.exe.<name>, aborting`.
2. **Resolves and hooks ntdll dispatcher entry points** (`KiUserApcDispatcher`, `KiUserCallbackDispatcher`) as an anti-debug / environment probe.
3. **Performs timing-sensitive waits** that behave differently under translation.

The dw-proton patch set addresses each of these. On Linux this is enough to launch the game; FineWine ports the same set to CrossOver's Wine 11.0.

> [!NOTE]
> The single most useful lineage fact: the original dw-proton dispatcher patch carried the comment `/* workaround for tpshell */`, tying the fix directly to the TenProtect shell. That comment was later removed when the patch was refactored — don't grep current sources for it. See [02 — dw-proton ACE patches inventory](02-dwproton-ace-patches.md).

---

## The fix commit and patch families

GE-Proton's maintainer identified the load-bearing change as dw-proton commit [`b816be489049a10453b470c6a12dcf552ea41773`](https://dawn.wine/dawn-winery/dwproton/commit/b816be489049a10453b470c6a12dcf552ea41773) — described loosely as "4 misc patches imported from upstream wine." In practice the port spans three functional families plus a later regression set:

| Family | Module | Purpose | Origin |
|---|---|---|---|
| **em-backports** | `ntoskrnl.exe` | Implement/stub the kernel exports ACE calls | Etaash Mathamsetty |
| **int3 dispatcher spoof** | `kernel32.dll` | Defeat the `KiUser*Dispatcher` probe | Ziia Shi / gated by NelloKudo |
| **QPC timing** | `ntdll.so` | Make relative waits timing-stable | Etaash Mathamsetty |
| **ace-core/** (regression) | `ntoskrnl.exe`, `lsass.exe`, `wineboot.exe` | Handle the late-2026 `ACE-CORE*.sys` driver | FineWine / downstream |

> [!IMPORTANT]
> **Structural note for anyone reading upstream.** dw-proton deleted its `patches/wine/` folder between releases `11.0-1` and `11.0-2` and moved the Wine patches into a submodule fork (`dawn-winery/wine-dwproton`, branch `base`). To port these patches, diff that fork against its upstream Wine base — do **not** look for `patches/wine/`. FineWine's ported copies live under [`patches/x64/stage2-dwproton/`](https://github.com/stoicswe/Endfield_FineWine/tree/main/patches).

---

## 1. `ntoskrnl.exe` em-backports (kernel routines)

ACE's user-mode code talks to its (emulated) kernel driver, which expects standard NT kernel exports. Stock Wine leaves many of these unimplemented, producing the `unimplemented function … aborting` failure. The em-backports add implementations and stubs.

FineWine ships **17 backported routines** in `ntoskrnl.exe`:

| Category | Functions |
|---|---|
| Guarded mutex primitives | `KeAcquireGuardedMutex`, `KeReleaseGuardedMutex` |
| Process & session metadata | `PsGetProcessSessionId`, `PsGetProcessCreateTimeQuadPart`, `PsGetThreadProcess`, `PsGetProcessImageFileName`, `SeLocateProcessImageName` |
| Token & security | `PsReferencePrimaryToken` |
| Bug-check callbacks | `KeRegisterBugCheckCallback`, `KeRegisterBugCheckReasonCallback`, `KeDeregisterBugCheckReasonCallback` |
| Memory & thread tracking | `MmGetVirtualForPhysical`, `MmGetPhysicalMemoryRanges`, `PsGetContextThread`, `KeCapturePersistentThreadState` |
| Process object fix | `create_process_object` fixup in `ntoskrnl.c` |

The upstream set also carries `PsGetProcessPeb` and a `SeLocateProcessImageName` follow-up fix. Most are plain portable C with no architecture guards, so they build for both x86_64 and arm64.

> [!TIP]
> **Superset reference.** If a future ACE build aborts on an `ntoskrnl` export dw-proton doesn't cover, the [`Etaash-mathamsetty/wine-ntoskrnl`](https://github.com/Etaash-mathamsetty/wine-ntoskrnl) project implements additional functions (synchronization barriers, `KeIpiGenericCall`, `MmMapLockedPagesSpecifyCache`, flag/`INT` emulation) that can be pulled from.

---

## 2. `KiUser*Dispatcher` int3 spoof (`kernel32.dll`)

**tpshell** (the VMProtect/TenProtect layer in `EndfieldBase.dll`) resolves `KiUserApcDispatcher` and `KiUserCallbackDispatcher` via `GetProcAddress` to detect debugger presence and intercept the dispatchers. The patch spoofs `GetProcAddress` for these two symbols to return a small `int3` stub, satisfying the probe without exposing the real dispatcher addresses.

From `dlls/kernel32/module.c` (abridged):

```c

# ifdef __x86_64__

static BOOL needs_int3_hack(void)
{
    /* gated to Endfield.exe / EM-Win64-Shipping.exe, or PROTON_ENABLE_INT3_HACK=1 */
    ...
}
static void __attribute__((naked)) int3_stub( void )
{ asm("int3\t\n" "int3\t\n" "int3\t\n" "int3\t\n"); }

# endif

```python

…and in `get_proc_address()`:

```c

# ifdef __x86_64__

    if (needs_int3_hack() &&
        (strcmp(function,"KiUserApcDispatcher")==0 ||
         strcmp(function,"KiUserCallbackDispatcher")==0))
    { FIXME("HACK: returning int3 stub instead of %s\n", function); return (FARPROC)&int3_stub; }

# endif

```python

**Mechanism:** ACE resolves these ntdll dispatcher entry points to hook them / probe the environment. Returning four `int3` (`0xCC`) breakpoints defeats the probe so ACE initialization proceeds.

> [!WARNING]
> **This is the most architecture-fragile patch.** It is guarded by `#ifdef __x86_64__`, so it only compiles into an **x86_64** Wine build (the CrossOver-under-Rosetta configuration FineWine targets). A native arm64 CrossOver build compiles it out entirely — `asm("int3")` is meaningless on ARM, and an equivalent `brk #0` implementation would have to be written from scratch. This is a key reason FineWine pins to an x86_64 CrossOver base. See [CrossOver Wine architecture](03-crossover-wine-architecture.md).

The gate matches a process whose image name is `Endfield.exe` **or** `EM-Win64-Shipping.exe`, and can be force-enabled with `PROTON_ENABLE_INT3_HACK=1`.

---

## 3. `NtDelayExecution` via QPC timing (`ntdll.so`)

ACE performs timing checks that are sensitive to sleep granularity. The patch replaces relative (negative-timeout) waits with a high-resolution QueryPerformanceCounter spin loop, avoiding anti-cheat timeouts. From `dlls/ntdll/unix/sync.c`:

```c
else if (timeout->QuadPart < 0) {
    timeout_t when = -timeout->QuadPart, diff;
    LARGE_INTEGER now;
    NtQueryPerformanceCounter( &now, NULL );
    when += now.QuadPart;
    for (;;) {
        struct timeval tv;
        NtQueryPerformanceCounter( &now, NULL );
        diff = (when - now.QuadPart + 9) / 10;   /* QPC 100ns ticks → µs */
        if (diff <= 0) break;
        tv.tv_sec = diff / 1000000; tv.tv_usec = diff % 1000000;
        if (select( 0, NULL, NULL, NULL, &tv ) != -1) break;
    }
}
```sql

Commit message: *"Some applications are very timing sensitive."* This patch is portable C and builds for both architectures.

> [!NOTE]
> **macOS caveat.** This was validated on Linux x86_64. Under Rosetta 2 plus CrossOver's MSync, busy-wait timing can diverge. In practice it is stable on the tested M4 Pro / M3 setups, but it is the patch to revisit first if ACE trips intermittently on timing during long sessions.

---

## 4. The ACE-CORE regression set (`ace-core/`)

> **Status (late 2026): fixed and hardware-verified.** A game update replaced `ACE-BASE.sys` with a hardened `ACE-CORE*.sys` driver. The regression and its fixes are documented in full in [14 — The ACE-CORE regression](14-ace-core-regression.md); this section summarizes what the `ace-core/` patches add on top of the three families
