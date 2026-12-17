# FineWine Wiki — Engineering Reference: CrossOver Wine Architecture

## Overview

This page documents the architecture of CrossOver's Wine implementation on Apple Silicon macOS, detailing how it differs from upstream Wine and Proton, the key innovations (particularly `win32on64`), and the bundle layout that the FineWine project interacts with.

> **Status (2026-12-10):** historical research (2026-07). Still useful background for the x64 patcher. CrossOver ARM (a native ARM64 build with no Rosetta) has since shipped as a preview; that work is in [17](17-arm-logo-freeze.md) and [19](19-arm-wine-11.21.md).

---

## What CrossOver Is

CrossOver (CodeWeavers) is a commercial Wine distribution. Its Wine is a **fork of upstream Wine** with CodeWeavers patches, still governed by **LGPL-2.1** for the Wine portions (`COPYING.LIB`) — which is why the source must be published.

- **Source tarballs:** <https://www.codeweavers.com/crossover/source> (directory listing returns HTTP 403 to automated fetches — exact newest filename unverified)
- **Git mirror:** `github.com/tbodt/crossover-wine` (LGPL-2.1). The active build fork used by the community is **`Gcenx/winecx`** (branch `crossover-wine`).

> **Confidence:** high

---

## `win32on64` — The Central macOS Innovation

Apple removed all 32-bit code and libraries starting with **macOS 10.15 Catalina** — no 32-bit dyld, no 32-bit system libraries. Classic 32-bit Wine and classic WoW64 therefore cannot run. CrossOver's answer is **`win32on64`**:

- **Runs 32-bit x86 Windows code inside a single 64-bit macOS process.** `[confidence: high — CONFIRMED]`
- **Relies on a Catalina-era kernel feature** allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT (local descriptor table)** / `i386_set_ldt`. On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need. `[confidence: high — CONFIRMED via Gcenx/wine-on-mac]`
- **All of Wine's own support code and every macOS dependency library stay 64-bit**; only guest Windows code runs 32-bit. 16-bit executables are unsupported.
- **Requires a custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.** `[confidence: high — CONFIRMED]`
- **Enabled with** `./configure --enable-win32on64`. Resulting loader binaries are named **`wine32on64`** (and `wine32on64-preloader` — the `-preloader` suffix is `[confidence: medium]`, consistent with upstream naming but not directly confirmed).
- **This is architecturally different from Microsoft/Wine WoW64**: win32on64 is macOS-specific and compiler-dependent, which is why upstream Wine never merged it.

> **Confidence:** high

---

## Apple Silicon: It's x86_64 Under Rosetta 2

**On Apple Silicon, CrossOver Wine is an x86_64 build.** The whole 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and win32on64's 32-bit guest code is x86-emulated on top of that.

```text
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync