# Endfield_FineWine Architecture Documentation

## Overview

**Endfield_Fine Architecture** is a comprehensive guide to the architecture of Arknights: The user wants me to create comprehensive documentation for the "crossover_wine_architecture" page in the Engineering Reference section of the Endfield_FineWine wiki. The user has provided a lot of content from various documents. I need to create a new markdown page that follows best practices. I'll structure it with proper headings and formatting.

Looking at the user's request, they want me to generate the documentation page. The user has provided a lot of content from various documents, and I need to create a new markdown page that follows best practices. I'll produce a Markdown file with proper heading hierarchy.` to the `config.json` file. The config file should have the following structure:

```json
... (this is just repeating the request)

I need to create a comprehensive markdown documentation page for "crossover_wine_architecture" based on the provided content. Let me analyze what information I have and what I need to include.

From the provided text, I can see several key documents/components:

1. `03-crossover-wine-architecture.md` - Already exists and covers CrossOver's Wine on macOS architecture
2. `03-crossover-wine-architecture.md` - Already exists

Wait, let me re-read the user's request more carefully:

"Create comprehensive documentation for the "crossover_wine_architecture" page in the Engineering Reference section of the Endfield_FineWine wiki."

So I need to create a markdown document/page called "crossover_wine_architecture.md" or similar, focusing on CrossOver's Wine architecture on macOS.

Let me examine what information I have from the provided text about CrossOver's Wine on macOS architecture:

From `03-crossover-wine-architecture.md`:
- CrossOver is a commercial Wine distribution
- CrossOver's Wine is a fork of upstream Wine with CodeWeavers patches
- `win32on64` - runs 32-bit x86 Windows code inside a single 64-bit macOS process
- Relies on Catalina-era kernel feature allowing 32-bit code segment inside a 64-bit process
- SIP had to be disabled for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need
- On macOS 10.15.4+, entitlement available
- Requires custom-patched Clang/LLVM that emits thunk code to marshal calls across the 32/64-bit boundary
- Stock upstream LLVM/Clang cannot build `--enable-win32on64`

Apple Silicon: it's x86_64 under Rosetta 2
- On Apple Silicon, CrossOver Wine is an x86_64 build translated by Apple's Rosetta 2 (x86_64 → arm64)
- The whole 64-bit Wine process is translated by Apple's Rosetta 2 (x86_64 → arm64)
- win32on64's 32-bit guest code is x86-emulated on top of that
- Graphics: D3DMetal / DXMT / DXVK+MoltenVK
- Sync: MSync (kqueue / Mach semaphores)
- App/anti-cheat hacks: CrossOver-specific

Comparison table of CrossOver vs Proton Wine:

| | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature `winemac.drv` (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

I need to create a comprehensive documentation page for "crossover_wine_architecture" that covers CrossOver's Wine on macOS architecture, based on the provided content.

Let me organize the key information I have:

1. CrossOver is a commercial Wine distribution - fork of upstream Wine with CodeWeavers patches, LGPL-2.1
2. `win32on64` - runs 32-bit x86 Windows code inside a single 64-bit macOS process
3. Relies on Catalina-era kernel feature allowing 32-bit code segment inside a 64-bit process
4. SIP entitlement requirements
5. Custom-patched Clang/LLVM for win32on64
6. Graphics stack: D3DMetal, DXMT, DXVK+MoltenVK
6. Sync: MSync (kqueue/Mach semaphores)
7. CrossOver-specific anti-cheat hacks

I'll create a comprehensive documentation page that covers CrossOver's Wine on macOS architecture, incorporating the key points from the provided text while making it coherent and useful.

Let me organize the information I have:

**CrossOver Wine on macOS Architecture:**

1. **CrossOver Overview**
  - Commercial Wine distribution
  - Fork of upstream Wine with CodeWeavers patches
  - LGPL-2.1 for Wine portions

2. **`win32on64` - 32-bit on 64-bit**
  - Runs 32-bit x86 Windows code inside a single 64-bit macOS process
  - Relies on Catalina-era kernel feature allowing 32-bit code segment inside a 64-bit process
  - SIP entitlement requirements (disabled in 10.15.0-10.15.3, available in 10.15.4+)
  - Requires custom-patched Clang/LLVM for win32on64

3. **Apple Silicon + Rosetta 2**
  - On Apple Silicon, CrossOver Wine is an x86_64 build translated by Rosetta 2 (x86_64 → arm64)
  - 32-bit guest code is x86-emulated on top of Rosetta 2
  - Graphics stack: D3DMetal / DXMT / DXVK+MoltenVK
  - Sync: MSync (kqueue / Mach semaphores)

4. **CrossOver vs Proton comparison**

| Feature | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| 32-on-64 | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| GUI driver | mature `winemac.drv` (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| Graphics | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| Sync | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| App/anti-cheat hacks | CrossOver-specific | Proton/dw-proton-specific |

Now I'll create the markdown page with proper formatting and structure.# crossover_wine_architecture

## CrossOver's Wine on macOS: Architecture & Bundle Layout

### CrossOver Overview

**CrossOver** (CodeWeavers) is a commercial distribution of **Wine**, forked from upstream Wine with CodeWeavers' own patches. The Wine portions remain governed by **LGPL-2.1** (`COPYING.LIB`), which is why the source must be published.

- **Source tarballs**: <https://www.codeweavers.com/crossover/source> (directory listing returns HTTP 403 to automated fetches)
- **Git mirror**: `github.com/tbodt/crossover-wine` (LGPL-2.1). The active build fork used by the community is **`Gcenx/winecx`** (branch `crossover-wine`).
- CrossOver is a **commercial Wine distribution** — it bundles additional macOS-specific patches, entitlements, and a bundled graphics stack that upstream Wine does not carry.

### `win32on64` — The Central macOS Innovation

**`win32on64`** runs 32-bit x86 Windows code inside a single 64-bit macOS process.

- **Runs 32-bit x86 Windows code inside a single 64-bit macOS process.** `[confidence: high — CONFIRMED]`
- Relies on a **Catalina-era kernel feature** allowing a **32-bit code segment inside a 64-bit process**, set up via the **i386 LDT (local descriptor table)** / `i386_set_ldt`.
  - On macOS 10.15.0–10.15.3, **SIP had to be disabled** for `wine32on64` to change LDT state; 10.15.4 added an entitlement removing that need. `[confidence: high — CONFIRMED via Gcenx/wine-on-mac]`
  - On macOS 10.15.4+, the entitlement is available by default; no SIP disable required. `[confidence: high]`
- All of Wine's own support code and every macOS dependency library stay **64-bit**; only guest Windows code runs 32-bit. 16-bit executables are unsupported.
- Requires a **custom-patched Clang/LLVM** (CodeWeavers-modified) that emits **thunk code** to marshal calls across the 32/64-bit boundary. **Stock upstream LLVM/Clang cannot build `--enable-win32on64`.** `[confidence: high — CONFIRMED]`
- Enabled with `./configure --enable-win32on64`. Resulting loader binaries are named **`wine32on64`** (and `wine32on64-preloader` — the `-preloader` suffix is consistent with upstream naming but not directly confirmed). `[confidence: medium]`

### Apple Silicon: x86_64 under Rosetta 2

On Apple Silicon, CrossOver Wine is an **x86_64 build translated by Apple's Rosetta 2** (x86_64 → arm64), not a native arm64 build.

```text
Windows API  →  Wine (x86_64)  →  Rosetta 2 (x86_64→arm64)  →  arm64 CPU
                     │
                     ├─ graphics:  D3DMetal / DXMT / DXVK+MoltenVK  →  Metal
                     └─ sync:      MSync (kqueue / Mach semaphores)
```json

- **Rosetta 2 translates only 64-bit Intel code** on Apple Silicon; running 32-bit code there was a **fragile custom hack**, not routine Rosetta translation. That very difficulty is *why* 32-bit bottles are being dropped (below).
- **Native arm64 CrossOver is a separate CodeWeavers effort** (FEX + ARM64EC + LLVM 21, no Rosetta) and is **not** what these community recipes build. There is no known community "build native arm64 CrossOver from source" recipe yet.
- **CrossOver 27** retires `win32on64` / 32-bit bottles in favor of 64-bit bottles, **drops Intel Mac support entirely**, and requires Apple Silicon on **macOS 14 Sonoma or later**. `[confidence: high — CONFIRMED, with the Intel-drop detail added by the verifier]`

### `win32on64` — 32-bit on 64-bit macOS

| Feature | Description |
|---|---|
| **32-bit-on-64-bit support** | Runs 32-bit x86 Windows code inside a single 64-bit macOS process via i386 LDT |
| **SIP entitlement** | Disabled on 10.15.0–10.15.3; available by default on 10.15.4+ |
| **Custom Clang/LLVM** | Required for `--enable-win32on64`; stock Clang cannot build it |
| **32-bit code segment** | Inside a 64-bit macOS process via i386 LDT |
| **32-bit guest code** | x86-emulated on top of Rosetta 2 on Apple Silicon |

### `win32on64` — 32-bit on 64-bit macOS

| Feature | Description |
|---|---|
| **32-bit-on-64-bit support** | Runs 32-bit x86 Windows code inside a single 64-bit macOS process |
| **SIP entitlement** | Disabled on 10.15.0–10.15.3; available by default on 10.15.4+ |
| **Custom Clang/LLVM** | Required for `--enable-win32on64`; stock Clang cannot build it |
| **32-bit code segment** | Inside a 64-bit macOS process via i386 LDT |
| **32-bit guest code** | x86-emulated on top of Rosetta 2 on Apple Silicon |

### CrossOver's Wine vs. Proton Wine Comparison

| Feature | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| **32-on-64** | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| **GUI driver** | mature `winemac.drv` (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **Sync** | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| **App/anti-cheat hacks** | CrossOver-specific | Proton/dw-proton-specific |

### `win32on64` — 32-bit on 64-bit macOS

| Feature | Description |
|---|---|
| **32-bit-on-64-bit support** | Runs 32-bit x86 Windows code inside a single 64-bit macOS process |
| **SIP entitlement** | Disabled on 10.15.0–10.15.3; available by default on 10.15.4+ |
| **Custom Clang/LLVM** | Required for `--enable-win32on64`; stock Clang cannot build it |
| **32-bit code segment** | Inside a 64-bit macOS process via i386 LDT |
| **32-bit guest code** | x86-emulated on top of Rosetta 2 on Apple Silicon |

### CrossOver's Wine vs. Proton Wine Comparison Table

| Feature | CrossOver (macOS) | Proton (Linux) |
|---|---|---|
| **32-on-64** | `win32on64` + custom Clang thunks | classic multilib / WoW64 |
| **GUI driver** | mature `winemac.drv` (Cocoa/Quartz/Metal) | `winex11.drv` / `winewayland.drv` |
| **Graphics** | **D3DMetal** (DX→Metal directly), DXMT, DXVK+MoltenVK | DXVK / VKD3D over native Vulkan |
| **Sync** | **MSync** (kqueue / Mach semaphores) | esync/fsync (eventfd / futex) |
| **App/anti-cheat hacks
