# Known Issues

This page tracks known issues with FineWine (standalone) and the FineWine Patcher (patched CrossOver). Issues are organized by component and include status, workarounds, and links to related documentation.

> [!NOTE]
> This page covers **known issues with workarounds or fixes**. For general troubleshooting steps, see [Troubleshooting](troubleshooting.md). For the technical architecture behind these issues, see [Technical Architecture](technical.md).

---

## Issue Status Legend

| Status | Meaning |
|--------|---------|
| 🟢 **Fixed** | Resolved in a released version |
| 🟡 **Workaround** | Not fixed, but a reliable workaround exists |
| 🔴 **Open** | Known issue, no fix or workaround yet |
| 🟠 **Partial** | Partially fixed, some cases remain |
| ⚪ **Wontfix** | Known limitation, unlikely to be fixed |

---

## FineWine Patcher (Patched CrossOver) — Arknights: Endfield

### Anti-Cheat & Launch

| Issue | Status | Description | Workaround / Fix | Related |
|-------|--------|-------------|------------------|---------|
| **ACE "driver error 13" on launch** | 🟢 Fixed | ACE kernel driver (`ACE-BASE.sys`) failed Rosetta 2 privileged instruction check (`mov cr3`) | Fixed by Rosetta signal fix #2 in `ntdll.so` (patches/x64/stage1-macos/0001) | [technical.md#2](technical.md#2-the-novel-discoveries-rosetta-2-bug-fixes), [12](project-information/12-stage1-protector-fault.md) |
| **ACE-CORE driver bugcheck `0x65636157` ("Wace")** | 🟢 Fixed | October 2026 game update introduced `ACE-CORE*.sys` that bugchecks at `DriverEntry` | Fixed by `ace-core` patch series (0001–0020): `DriverInit` return address spoof + `lsass.exe` stub | [14](project-information/14-ace-core-regression.md#11-the-downstream-fix--ported-into-patchesx64stage2-dwprotonace-core) |
| **ACE-CORE "Tace" watchdog (`0x65636154`)** | 🔴 Open | Background watchdog thread times out ~1s after driver init; services report `STOPPED`/exit 1067 | **Cosmetic only** — user-mode ACE runs, gameplay unaffected. Kernel component not functional. | [14](project-information/14-ace-core-regression.md#139-runtime-tace-is-a-timed-notify-routine-handshake-new-2026-10-15) |
| **Game relaunches in loop (protector stack overflow)** | 🟢 Fixed | VMProtect/TenProtect (`EndfieldBase.dll`) hits Rosetta fault on `0F 1F` NOP → collided unwind → stack overflow | Fixed by Rosetta signal fix #1: decode and skip multi-byte NOPs in `ntdll.so` | [12](project-information/12-stage1-protector-fault.md), [10](project-information/10-milestone-1-results.md) |
| **Launcher opens then immediately closes** | 🟡 Workaround | QtWebEngine/Chromium renderer (`QtWebEngineProcess.exe`) crashes on CrossOver GUI start path | Start launcher via `wine --cx-app` instead of CrossOver's Start button | [troubleshooting.md#the-gryphline-launcher-opens-and-immediately-closes](troubleshooting.md#the-gryphline-launcher-opens-and-immediately-closes), [15](project-information/15-launcher-qtwebengine-crash.md) |
| **Launcher opens inconsistently, leaves orphaned processes** | 🟡 Workaround | Rosetta/ACE timing interaction with MSync, especially on D3DMetal | Disable MSync: `MSYNC=0 BACKEND=d3dmetal UPDATE=1 ./scripts/create-bottle.sh` | [troubleshooting.md#the-launcher-opens-inconsistently](troubleshooting.md#the-launcher-opens-inconsistently) |

### Graphics & Rendering

| Issue | Status | Description | Workaround / Fix | Related |
|-------|--------|-------------|------------------|---------|
| **White/blank screen after game update** | 🟡 Workaround | Game update resets renderer to DirectX 12 → `vkd3d` cannot compile DXIL shaders | Use **Launch with DirectX 11** in Gryphline launcher (passes `-force-d3d11`) | [troubleshooting.md#white-or-blank-screen](troubleshooting.md#white-or-blank-screen-very-common-after-a-game-update), [graphics-performance.md#renderer](graphics-performance.md#renderer-directx-11-recommended-or-vulkan) |
| **DXMT white screen after resolution/V-Sync change** | 🟢 Fixed | Wine 11.0 left old macOS client surface behind on swapchain recreation | Backport `win32u` patch 0011 (reuse client surfaces). Rebuild patched Wine or update Patcher. | [troubleshooting.md#dxmt-turns-white](troubleshooting.md#dxmt-turns-white-after-changing-resolution-display-mode-or-v-sync-or-after-returning-from-focus-loss) |
| **DXMT DLSS → black screen (`NGX: missing evaluation parameter Color`)** | 🟡 Workaround | CrossOver 26.3's DXMT 0.80 cannot convert `SetVoidPointer` textures to `ID3D11Resource*` | Use **TAAU** or **AMD FSR3** upscaling instead of DLSS on stock DXMT | [troubleshooting.md#dxmt-enabling-dlss](troubleshooting.md#dxmt-enabling-dlss-turns-the-scene-black), [technical.md#dlss-under-dxmt](technical.md#dlss-under-dxmt-stock-and-patched-builds) |
| **Vulkan: logout on teleport to Snowy Forest** | 🟢 Fixed | GPU hang kills WindowServer (MoltenVK 1.2.10 swapchain bug) | Patched MoltenVK 1.4.2 bundled in Patcher fixes this | [troubleshooting.md#vulkan-logged-out](troubleshooting.md#vulkan-logged-out-with-every-app-closed-after-teleporting-to-snowy-forest), [graphics-performance.md#the-vulkan-renderer](graphics-performance.md#the-vulkan-renderer) |
| **Vulkan: stretched/blocky bushes & grass after MoltenVK update** | 🟡 Workaround | Stale `vulkan_pso_cache.bin` reused with new MoltenVK build | Delete cache: `rm ".../LocalLow/Gryphline/Endfield/vulkan_pso_cache.bin"` | [troubleshooting.md#vulkan-bushes](troubleshooting.md#vulkan-bushes-and-grass-render-as-odd-stretched-polygons), [graphics-performance.md#the-vulkan-renderer](graphics-performance.md#the-vulkan-renderer) |
| **High Resolution Mode → white screen** | 🟢 Known | Bottle setting "High Resolution Mode" breaks rendering | **Leave it off** (default in `create-bottle.sh`) | [troubleshooting.md#white-screen-with-high-resolution](troubleshooting.md#white-screen-with-high-resolution-mode-on), [#2](https://github.com/stoicswe/Endfield_FineWine/issues/2) |
| **D3DMetal 4.0b3+ framework with 3.0 DLLs → launcher crash** | 🟢 Fixed | Patcher's GPTK step replaced framework but not DLLs; 4.0b3+ uses jump table | Patcher now installs matching DLLs; **Repair D3DMetal** button fixes existing copies | [18](project-information/18-d3dmetal-glue-mismatch.md), [troubleshooting.md#launcher-never-shows-window](troubleshooting.md#the-launcher-never-shows-a-window-with-d3dmetal-but-works-with-dxmt) |

### Performance & Memory

| Issue | Status | Description | Workaround / Fix | Related |
|-------|--------|-------------|------------------|---------|
| **Memory-pressure freeze on 16 GB Macs** | 🟡 Workaround | Unified memory exhaustion: swap climbs, free memory ~0, picture freezes, sound continues | Force-quit `Endfield.exe`, quit background apps, lower Texture Quality, cap FPS at 60 | [14-performance-on-16gb-macs.md](14-performance-on-16gb-macs.md#the-memory-pressure-freeze), [performance.md](performance.md#macbook-air-not-recommended) |
| **MacBook Air thermal throttling** | ⚪ Wontfix | No fan → sustained Rosetta translation throttles to heavy stuttering | **Use actively cooled Mac** (MacBook Pro, Mac Studio, Mac mini) | [performance.md](performance.md#macbook-air-not-recommended) |
| **DXMT lock stalls (59+ waits >5s in 10 min)** | 🟡 Workaround | DXMT + MSync causes frequent loader/heap lock contention | Disable MSync: `MSYNC=0` in bottle settings | [19](project-information/19-arm-wine-11.21.md#dxmt-stalls-far-more-than-vulkan), [troubleshooting.md](troubleshooting.md#the-launcher-opens-inconsistently) |
| **Shader compilation stutter (first visits to new areas)** | 🟡 Expected | First-seen shaders compile synchronously; improves as cache warms | Play through areas once to warm cache; DXMT has less stutter than D3DMetal | [performance.md](performance.md#measured-performance-october-2026), [technical.md](technical.md#measured-performance-october-2026) |

### Setup & Deployment

| Issue | Status | Description | Workaround / Fix | Related |
|-------|--------|-------------|------------------|---------|
| **"CrossOver.app is version X, expected 26.3"** | 🟢 Fixed | Swap script requires exact CrossOver 26.3 for Wine ABI match | Install CrossOver 26.3 specifically | [troubleshooting.md#crossoverapp-is-version-x](troubleshooting.md#crossoverapp-is-version-x-expected-263) |
| **"CrossOver_Endfield_Patch is damaged" / exit 137** | 🟢 Fixed | Bundle signature seal broken after module swap | Re-run `swap-into-crossover.sh` (re-seals bundle); or manual `codesign --force --sign - --preserve-metadata=entitlements` | [troubleshooting.md#crossover_endfield_patch-is-damaged](troubleshooting.md#crossover_endfield_patch-is-damaged-and-cant-be-opened-over-and-over), [05](project-information/05-swapping-into-crossover.md#verified-recipe-2026-09-crossover-2630--macos-270--m4) |
| **Old launchers open stock CrossOver** | 🟢 Fixed | CrossOver bakes creating app's bundle ID into program stubs | Delete `~/Applications/CrossOver/...` stubs; recreate bottle/launcher from patched app | [troubleshooting.md#clicking-a-bottles-program](troubleshooting.md#clicking-a-bottles-program-or-an-old-arknights-endfieldapp-opens-the-stock-crossover) |
| **Program stubs reported as damaged** | 🟡 Known | CrossOver-generated stubs in `~/Applications/CrossOver/` have invalid signatures | Start programs from CrossOver window, not stubs/Spotlight/Launchpad | [troubleshooting.md#program-stubs-reported-as-damaged](troubleshooting.md#program-stubs-reported-as-damaged) |
| **GRYPHLINK not listed in bottle (only "Uninstall")** | 🟡 Workaround | Launcher shortcuts not registered with CrossOver menus | Run `cxmenu --bottle "Arknights Endfield" --install` from patched app | [troubleshooting.md#gryphlink-isnt-listed](troubleshooting.md#gryphlink-isnt-listed-in-the-bottle) |

---

## FineWine (Standalone App)

### Runtime & Compatibility

| Issue | Status | Description | Workaround / Fix | Related |
|-------|--------|-------------|------------------|---------|
| **32-bit games largely untested** | 🟡 Known | 32-bit installers/programs work; 32-bit games minimally tested | Report specific games; use `FEX_SMCGRANULE=4096` if code-rewrite hangs | [25](project-information/25-32-bit-programs-and-installers.md), [33](project-information/33-rewritten-code-and-16k-pages.md) |
| **FEX code-rewrite hang on 16K pages** | 🟢 Fixed | Stale JIT code on 16K host pages caused crashes (HoYo launcher) | FEX patches 0013/0014: trap whole 16K host pages | [33](project-information/33-rewritten-code-and-16k-pages.md), [53](project-information/53-fex-2612-update.md) |
| **Silver Palace crash at startup (4KB no-access pages)** | 🟢 Fixed | Protector keeps 4KB pieces `PAGE_NOACCESS`; 16K host page union allowed read | Runtime patch 0151: precise 4KB page permissions in `ntdll/unix` | [33](project-information/33-rewritten-code-and-16k-pages.md#fourth-bug-of-the-class-4-kb-no-access-pieces) |
| **Silver Palace freeze (FEX lock inversion)** | 🟢 Fixed | `ThreadCreationMutex` vs code invalidation lock order inversion | FEX patch 0018: read guest code via `FEXReadGuestCode` | [33](project-information/33-rewritten-code-and-16k-pages.md#after-0151-the-freeze) |
| **Silver Palace fault names wrong page (straddling instruction)** | 🟢 Fixed | FEX decoder reported fault at instruction start, not first missing byte | FEX patch 0019: record partial decode length | [33](project-information/33-rewritten-code-and-16k-pages.md#entering-the-world-the-fault-named-the-wrong-page) |

### Graphics & Rendering

| Issue | Status | Description | Workaround / Fix | Related |
|-------|--------|-------------|------------------|---------|
| **DXVK D3D9: Portal 2 loses device loading level** | 🔴 Open | `Lost VkDevice ... Internal Error` during level load; validation shows GPU timeout | Try disabling antialiasing or lowering resolution; not yet debugged | [31](project-information/31-direct3d-9-on-vulkan.md#where-it-stopped) |
| **DXVK D3D9: depth-comparing sampling broken** | 🟡 Known | `patches/dxvk/0002` removed depth-comparing samplers → shadows wrong | Proper fix needs separate binding in DXVK; not yet implemented | [31](project-information/31-direct3d-9-on-vulkan.md#known-shortcomings-of-the-dxvk-path) |
| **MoltenVK 1.2.10: black window after FPS/V-Sync change** | 🟢 Fixed | Swapchain recreation bug | Patched MoltenVK 1.4.2 bundled in runtime | [graphics-performance.md#the-vulkan-renderer](graphics-performance.md#the-vulkan-renderer) |
| **MetalFX upscaling not wired into settings** | 🟡 Partial | `DXMT_METALFX_SPATIAL_SWAPCHAIN=1` works but no UI toggle | Use environment variable or prefix setting | [20](project