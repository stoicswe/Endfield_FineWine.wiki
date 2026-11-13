# Swapping into CrossOver — Engineering Reference

This page is the engineering write-up of the **module swap**: how the custom-patched Wine built by [`scripts/build-wine.sh`](../scripts/build-wine.sh) is deployed into a copy of `CrossOver.app` to produce `CrossOver_Endfield_Patch.app`. It explains *why* the swap is surgical, *what* gets replaced, and *how* the bundle is re-sealed so macOS will still load it.

For the quick, task-oriented version (copy-paste commands), see **[installation.md §2–§3](installation.md)**. For the underlying CrossOver-on-macOS architecture (`win32on64`, Rosetta 2, bundle layout), see **[03-crossover-wine-architecture.md](project-information/03-crossover-wine-architecture.md)**. For the full story of how the swap was validated, see **[13-working-solution.md](project-information/13-working-solution.md)**.

> [!IMPORTANT]
> **Order matters on a fresh install.** Patch CrossOver **first**, then create the bottle and install the Gryphline launcher **from the patched app**. CrossOver stamps every launcher it generates with the bundle identifier of the app that created it, so a bottle or launcher made in the stock app keeps reopening the stock CrossOver. See [Bundle identifier separation](#bundle-identifier-separation-and-launcher-seed-templates) below.

---

## 1. The deployment model at a glance

The swap takes three inputs and produces one output:

```text
CrossOver.app (26.3, licensed)  ─┐
                                   ├─►  swap-into-crossover.sh  ─►  CrossOver_Endfield_Patch.app
build/wine-build64 (patched)   ─┘         (or manual steps)          (ad-hoc re-sealed, verified)
  (+ optional GPTK4 D3DMetal)   ─┘
```text

The output is a **full, standalone copy** of CrossOver — the original `/Applications/CrossOver.app` is never modified. Everything CrossOver needs (fonts, TLS, graphics runtimes, D3DMetal/DXMT/DXVK payloads, `winemac.drv`) stays as CodeWeavers shipped it; only a small set of Wine binaries is replaced.

---

## 2. Why a surgical module swap (not a full replacement)

CrossOver bundles proprietary components, a custom Clang toolchain, and graphics runtimes that cannot be rebuilt from the published Wine source alone. Rather than compile and ship a whole monolithic app, FineWine builds a **minimal, 64-bit-only Wine** and swaps **only the modules that carry the fixes**, letting CrossOver provide everything else.

This keeps the change surface tiny and auditable:

- The build is intentionally minimal (no bundled fonts/TLS/graphics libs) — see **[04-building-crossover-wine.md](project-information/04-building-crossover-wine.md)**.
- Only the anti-cheat and Rosetta-carrier modules cross over; the graphics stack is untouched (except the optional GPTK4 payload refresh).
- The LGPL obligations stay scoped to the swapped Wine modules — see [License](../README.md#license).

> [!NOTE]
> **CXPatcher alone is insufficient.** [`italomandara/CXPatcher`](https://github.com/italomandara/CXPatcher) upgrades a CrossOver copy's *graphics* dependencies (DXVK, D3DMetal/GPTK, MoltenVK) but does **not** replace the Wine binary or inject low-level components — its maintainer confirmed there is no supported path for that. The ACE fixes (custom `ntoskrnl.exe` functions, the `kernel32` int3 hack, the Rosetta signal fixes) require building a custom Wine and swapping the actual binaries. CXPatcher remains useful only for the graphics layer. See **[05-swapping-into-crossover.md](project-information/05-swapping-into-crossover.md)**.

---

## 3. What gets swapped — the module manifest

### 3.1 The core three modules

These carry every fix that gets Endfield past the VMProtect/TenProtect protector and the ACE anti-cheat:

| Patched module | Location in CrossOver | Contains |
|---|---|---|
| `ntdll.so` | `lib/wine/x86_64-unix/ntdll.so` | The two Rosetta 2 signal fixes (`0F 1F` NOP skip + `mov cr3` → `EXCEPTION_PRIV_INSTRUCTION`) and the `NtDelayExecution` QPC timing loop |
| `kernel32.dll` | `lib/wine/x86_64-windows/kernel32.dll` | The `KiUser*Dispatcher` `int3` spoof (defeats the tpshell dispatcher probe) |
| `ntoskrnl.exe` | `lib/wine/x86_64-windows/ntoskrnl.exe` | The 17 backported NT kernel routines ACE's driver calls |

The engineering behind each fix is documented in **[technical.md §2–§4](technical.md)** and **[13-working-solution.md](project-information/13-working-solution.md)**.

### 3.2 The ACE-CORE expansion (late-2026)

The October 2026 `ACE-CORE*.sys` regression (see **[14-ace-core-regression.md](project-information/14-ace-core-regression.md)**) widened the shipped set. The installers now carry these additional modules:

| Module | Type | Why |
|---|---|---|
| `lsass.exe` | **new file** (stock CrossOver has none) | ACE-CORE scans the process list for `lsass.exe` and fails `DriverInit` without one |
| `wineboot.exe` | replaced | Patched to start the `lsass.exe` stub |
| `wineserver` | replaced (server binary) | Adds kernel-object support for **Token** and **Directory** types that ACE-CORE enumerates |

> [!IMPORTANT]
> **`wineserver` is a server, not a DLL.** CrossOver ships the same binary at both `bin/wines
