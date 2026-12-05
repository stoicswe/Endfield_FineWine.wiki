# CrossOver Wine Architecture on macOS

> **Engineering Reference** · Source area: `crossover-wine-arch` (research + adversarial verification) · Overall reliability: **high**

This page documents how CodeWeavers' **CrossOver** implements Wine on macOS, why its architecture matters for running **Arknights: Endfield** on Apple Silicon, and how FineWine's surgical module swap fits into it. It is the architectural foundation for the build → swap → sign pipeline described in the [installation guide](installation.md) and the [technical overview](technical.md).

---

## 1. What CrossOver Is

CrossOver is a **commercial Wine distribution** from CodeWeavers. Its Wine is a **fork of upstream Wine** carrying CodeWeavers patches, still governed by **LGPL-2.1** for the Wine portions (`COPYING.LIB`) — which is precisely why the source must be published and why FineWine can build against it.

| Resource | Location | Notes |
|---|---|---|
| Source tarballs | `https://media.codeweavers.com/pub/crossover/source/` | Directory listing returns HTTP 403 to automated fetches |
| Git mirror | `github.com/tbodt/crossover-wine` | LGPL-2.1 |
| Community build fork | **`Gcenx/winecx`** (branch `crossover-wine`) | The active fork used by the community |

For the exact patch inventory and provenance, see [`patches/README.md`](patches/README.md).

---

## 2. The macOS 32-Bit Problem and `win32on64`

Apple removed **all 32-bit code and libraries** starting with **macOS 10.15 Catalina** — there is no 32-bit `dyld` and no 32-bit system library. Classic 32-bit Wine and classic WoW64 therefore cannot run. CrossOver's answer is **`win32on64`**, the central macOS-specific innovation.

### How it works

- **Runs 32-bit x86 Windows code inside a single 64-bit macOS process.**
- Relies on a Catalina-era kernel feature that allows a **32-bit code segment inside a 64-bit process**, set up through the **i386 LDT (Local Descriptor Table)** via `i386_set_ldt`.
  - On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state.
  - macOS 10.15.4 added an **entitlement** that removed that requirement.
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit. **16-bit executables are unsupported.**
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.**
- Enabled with `./configure --enable-win32on64`; the resulting loader binaries are named **`wine32on64`** (and `wine32on64-preloader`).

> [!IMPORTANT]
> `win32on64` is **architecturally different from Microsoft/Wine WoW64**. It is macOS-specific and compiler-dependent, which is exactly why upstream Wine never merged it.

### Why FineWine's x64 build sidesteps this entirely

Arknights: Endfield is **64-bit only**. FineWine therefore builds a **64-bit-only Wine** with the **standard toolchain** (Apple/Homebrew clang + `mingw-w64`), avoiding the (now-unavailable) patched CrossOver clang altogether. See [building CrossOver Wine from source](04-building-crossover-wine.md).

---

## 3. Apple Silicon: x86_64 Under Rosetta 2

**On Apple Silicon, CrossOver Wine is an x86_64 build.** The entire 64-bit Wine process is translated by Apple's **Rosetta 2** (x86_64 → arm64), and `win32on64`'s 32-bit guest code is emulated on top of that.

```mermaid
flowchart TD
    API["Windows API"] --> Wine["Wine (x86_64)"]
    Wine --> Rosetta["Rosetta 2 (x86_64 → arm64)"]
    Rosetta --> CPU["arm64 CPU"]
    Wine --> Graphics["D3DMetal / DXMT / DXVK + MoltenVK"]
    Graphics --> Metal["Metal"]
    Wine --> Sync["MSync (kqueue / Mach semaphores)"]
```

> [!CAUTION]
> The phrase *"32-bit guest code is x86-emulated on top of Rosetta 2"* **oversimplifies**. Rosetta 2 translates **only 64-bit Intel code** on Apple Silicon; running 32-bit code there was a **fragile custom hack**, not routine Rosetta translation. That very difficulty is *why* 32-bit bottles are being discontinued.

### Why the architecture matters for Endfield

The dw-proton int3 dispatcher spoof that lets Endfield launch is guarded by `#ifdef __x86_64__` — it **only compiles into an x86_64 Wine**. The x86_64-under-Rosetta configuration is therefore the *only* one where the load-bearing anti-cheat fix exists. This is documented in depth in the [technical architecture](technical.md) and [stage-2 patch inventory](02-dwproton-ace-patches.md).

---

## 4. The arm64 Transition (A Strategic Risk)

CodeWeavers has announced **native arm64 CrossOver** builds (Linux preview since Nov 2025, Mac in progress), intended to drop Rosetta 2 **before Apple removes Rosetta with ~macOS 28 (2027)**.

| Change | Impact |
|---|---|
| **CrossOver 27** retires `win32on64` / 32-bit bottles | 64-bit bottles only |
| Drops Intel Mac support entirely | Apple Silicon required |
| Requires **macOS 14 Sonoma or later** | Higher OS floor |

**Why this matters:** the platform is trending toward native arm64 exactly where the `#ifdef __x86_64__` int3 fix would vanish. FineWine pins to an **x86_64 CrossOver base** for now. The native-ARM path (FEX + ARM64EC) is tracked separately in [CrossOver ARM on Wine 11.21](19-arm-wine-11.21.md).

---

## 5. CrossOver vs. Proton: Why Patches Don't Port Cleanly

FineWine ports the Linux **dw-proton** ACE patches onto CrossOver's Wine. The two forks diverge in ways that force rebase work:

| Dimension | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| **32-on-64** | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| **GUI driver** | mature **`winemac.drv`** (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **Sync** | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| **Anti-cheat hacks** | CrossOver-specific | Proton/dw-proton-specific |

> [!NOTE]
> Because dw-proton patches were written against Proton's Wine, they **cannot be assumed to apply cleanly** to CrossOver's `winecx` tree. The full patch-level analysis is in [the dw-proton ACE patch inventory](02-dwproton-ace-patches.md).

---

## 6. Bundle Layout — The Files You Will Edit

Understanding the bundle is essential for the module swap. The CrossOver application is a self-contained `.app` whose Wine runtime lives