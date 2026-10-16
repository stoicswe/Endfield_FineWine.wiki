# Source References

This page consolidates every source consulted during the Endfield_FineWine research and implementation, grouped by topic. Each entry notes what it **proves** (not just that it exists), and confidence is tagged inline where it matters. Sites marked ⚠️ block automated fetching (Anubis proof-of-work wall or HTTP 403) — use a browser.

---

## ACE Anti-Cheat & Endfield

| Source | What it tells us |
|---|---|
| Endfield_FineWine issue **#43** (Oct-2026 `ACE-CORE` regression) | The regression report + two independent investigations (`LANCYPANCY`'s controlled CORE-vs-BASE comparison; `Shalistera`'s WoA `ACE-CORE.sysa` observation). |
| ⭐ `mary-ext/crossover-wine-endfield` (downstream fork; has the ACE-CORE fix) | The downstream fork that fixed ACE-CORE. |
| dwproton `_dw` commit `09a9cb034e` (`DriverInit` return-address kernel bits; fixes the ACE-CORE bugcheck) | The fix for the `0x65636157` bug check. |
| GE-Proton issue **#433** (the fix identification) | The fix identification. |
| dw-proton fix commit `b816be489…` | The original fix commit. |
| PCGamingWiki: Anti-Cheat Expert | ACE = rebranded TenProtect ("TP"). |
| PCGamingWiki: Arknights: Endfield | Endfield ships ACE; some ACE titles ship a user-mode-only variant on Wine Staging 10.5+. |
| Wikipedia: Anti-Cheat Expert | ACE background. |
| CVE-2024-22830 (ACE-BASE.sys) | Confirms the kernel-driver + user-mode-orchestrator model. |
| AreWeAntiCheatYet #1905 (Endfield status) | Endfield status. |
| rhea.dev: Endfield on Linux | Endfield runs on Linux via dw-proton. |
| ⚠️ WineHQ bug **59411** | The Linux failure signature (`unimplemented function ntoskrnl.exe.PsGetProcessImageFileName`). |

---

## dw-proton / GE-Proton / Wine ntoskrnl patches

| Source | What it tells us |
|---|---|
| ⚠️ dw-proton repo (Gitea, Anubis-walled) | The dw-proton repo. |
| ⚠️ dw-proton **Wine fork** (where the patches now live, branch `base`) | The Wine fork where patches live. |
| dw-proton GitHub mirror | Mirror. |
| Wine-fork proxy mirror (used to read current sources) | Proxy mirror. |
| Historical `patches/wine/` tree mirror | Historical tree. |
| `Etaash-mathamsetty/wine-ntoskrnl` | Reference implementations. |
| Valve Proton issue **#9331** (ACE `KeTryToAcquireGuardedMutex` family) | The "missing exports are necessary but not sufficient" case. |
| Wine MR **2044** (guarded-mutex implementations) | Upstream guarded-mutex implementations. |
| Wine bug **49224** (Denuvo `KeGenericCallDpc` family) | Analogous executive primitive gap. |
| dw-proton issue **#30** (Endfield `PsGetProcessExitStatus`) | Endfield-specific abort. |
| xia0ji233: "某FPS游戏反作弊分析" (2026-03-05) | RE of a "Neac"-generation ACE kernel driver. |
| `LaggyTMD/nte-driver-analysis` (Tencent ACE driver roles) | ACE driver roles. |
| `crystalidea/qt6windows7` (documents Chromium's `0xE0000008` = shared-memory OOM) | The Gryphline launcher crash signature. |
| wine-staging `ntdll-Hide_Wine_Exports` | Wine export-hiding patch. |
| wine-staging ntoskrnl stubs | Wine ntoskrnl stubs. |
| Wine `dlls/ntdll/version.c` | OS version reporting. |
| Proton version-spoof commit (Death Stranding build) | Version spoofing. |

---

## CrossOver Wine architecture & building

| Source | What it tells us |
|---|---|
| CrossOver source | Source tarballs. |
| Git mirror `tbodt/crossover-wine` | Git mirror. |
| `Gcenx/winecx` (`crossover-wine` branch) | Active build fork. |
| `Gcenx/wine-on-mac` | win32on64 + custom Clang. |
| `Gcenx/macOS_Wine_builds` | macOS Wine builds. |
| sarimarton compile gist | Compile recipe. |
| Alex4386 compile gist | Compile recipe. |
| `GabLeRoux/macos-crossover-wine-cloud-builder` (issue #51: cx-llvm unavailable) | cx-llvm unavailability. |
| MacPorts wine-crossover | MacPorts package. |
| carette.xyz CrossOver deep-dive | Architecture deep-dive. |
| CrossOver 27 "what's in/out" | CrossOver 27 changes. |
| ⚠️ CodeWeavers ARM64 preview | Native arm64 direction. |
| CrossOver 25 / Wine 10 (Phoronix) | CrossOver 25 release. |
| Wikipedia: CrossOver | CrossOver background. |
| AppleGamingWiki: CrossOver | CrossOver on macOS. |

---

## Swapping into CrossOver / code-signing / SIP

| Source | What it tells us |
|---|---|
| `italomandara/CXPatcher` | CXPatcher mechanism. |
| CXPatcher Discussion #239 (can't inject ntsync) | CXPatcher limitations. |
| `Gcenx/CrossOver-fixes` | Swapping pattern. |
| CodeWeavers: change bottle directory | Bottle path override. |
| CodeWeavers: advanced config | Advanced configuration. |
| Wikipedia: System Integrity Protection | SIP background. |
| Apple: About SIP | SIP details. |
| HackTricks: dangerous entitlements | Entitlements. |

---

## Graphics: GPTK / D3DMetal / DXMT / DXVK

| Source | What it tells us |
|---|---|
| Apple GPTK | GPTK background. |
| AppleGamingWiki: Game Porting Toolkit | GPTK details. |
| GPTK4 coverage | GPTK4 release. |
| CrossOver 26 Advanced Settings | Backend selection. |
| CrossOver changelog | Changelog. |
| `3Shain/dxmt` | DXMT source. |
| Endfield: force DX11 | DX11 requirement. |
| CrossOver compatibility: Endfield | Endfield compatibility. |
| Whisky | Whisky. |

---

## Rosetta 2 & Wine detection

| Source | What it tells us |
|---|---|
| Apple: Rosetta translation environment | Rosetta 2 detection surface. |
| hexacorn: detecting Wine via internal/legacy APIs | Wine fingerprint surface. |
| Rosetta AVX SIGILL | AVX limitations. |
| Rosetta internals (Linux VM context) | Rosetta internals. |
| Kernel-level anti-cheat overview | Anti-cheat overview. |

---

## The user's original research notes

| Source | What it tells us |
|---|---|
| `Arknights Endfield on macOS Crossover.md` (in `~/Downloads`) | The preliminary conversation that seeded this project. |

---

## Related documentation

- **[installation.md](installation.md)** — Full requirements, building, deploying, and running.
- **[graphics-performance.md](graphics-performance.md)** — Backend selection and GPTK4 upgrade.
- **[troubleshooting.md](troubleshooting.md)** — Common failures and fixes.
- **[13-working-solution.md](project-information/13-working-solution.md)** — The complete solution.
- **[14-ace-core-regression.md](project-information/14-ace-core-regression.md)** — The ACE-CORE regression analysis.
- **[mod-injection/README.md](mod-injection/README.md)** — Modding research.

---

## Conventions

- **Confidence** is tagged inline as `[confidence: high/medium/low]` on the claims where it matters.
- **⚠️ VERIFIER CAUTION** marks a place where the adversarial fact-check downgraded, corrected, or refuted the original research finding. Do not skip these — several are load-bearing.
- **macOS-specific unknowns** are called out explicitly, because nearly all primary evidence is from **Linux/Proton**, and Linux→macOS portability was the central risk of the project.
- Docs numbered `00`–`09` were written during the research/planning phase; `10`–`14` track implementation results. The unnumbered pages (`installation.md`, `graphics-performance.md`, `troubleshooting.md`) are the user-facing guides.