# Swapping into CrossOver

This document explains how to get a custom-built Wine into a CrossOver application bundle, which is necessary for running Arknights: Endfield on Apple Silicon macOS with the Endfield_FineWine patches.

## Overview

The Endfield_FineWine project requires building a custom version of Wine with specific patches to bypass Arknights: Endfield's anti-cheat measures. This custom Wine must then be deployed into a copy of CrossOver to replace the stock Wine components. This process involves:

1. Building the patched Wine from source
2. Swapping specific Wine modules into a CrossOver application bundle
3. Properly code-signing the modified bundle to satisfy macOS security requirements
4. Ensuring the modified bundle can launch successfully

## SIP and CrossOver Modifiability

System Integrity Protection (SIP) does not protect user-installed applications like CrossOver, so you do not need to disable SIP to patch it. SIP filesystem protection in `/Applications` only covers Apple's preinstalled applications (Safari, Terminal, Console, App Store, Notes, etc.). User-installed apps like CrossOver are freely modifiable with normal permissions.

The real barriers to modifying CrossOver are:
1. Code-signing integrity of the bundle
2. Gatekeeper/quarantine mechanisms

## What CXPatcher Does (and Does Not Do)

CXPatcher (`italomandara/CXPatcher`) is a SwiftUI drag-and-drop app that upgrades a copy of CrossOver with newer graphics dependencies (DXVK, D3DMetal/GPTK, MoltenVK, optionally DXMT). Its mechanism includes:

- Copying bundled replacement resources into the CrossOver tree via `safeResCopy` / `safeFileCopy`, renaming any pre-existing target to `<name>_orig` first
- Disabling files by renaming to `<name>_disabled` (`disable()` helper; `restoreFile`/`enable` revert)
- Stripping the bundle's code signature by default (it moves/disables `Contents/CodeResources` and `Contents/_CodeSignature` rather than re-signing)
- Overriding the bottle path to a `CXP`-prefixed folder (default `/Users/${USER}/CXPBottles`) by editing the embedded `CrossOver.conf`
- Outputting `CrossOver_patched.app`, leaving the original untouched

**Important limitation**: CXPatcher alone is insufficient for this project because it does not replace the wine binary or inject custom low-level components. As confirmed by CXPatcher's maintainer (Discussion #239), there is no supported path for injecting low-level components like ntsync; a custom sync/kernel implementation requires building a hybrid Wine, not dropping in a DLL.

**Implication**: The ACE fixes we need (custom `ntoskrnl.exe` functions, the int3 `kernel32` hack, Wine-hiding) cannot be delivered via CXPatcher. You must build a custom `win32on64` Wine and swap the actual binaries/libraries. CXPatcher is still useful as:
1. A proven pattern for editing the bundle and stripping the signature
2. The tool for the graphics layer (D3DMetal/DXMT/DXVK) once the game launches

## Swapping the Real Wine Binaries

This is a known community technique for integrating custom Wine builds with CrossOver:

1. Replace executables in `CrossOver.app/Contents/SharedSupport/CrossOver/bin` (e.g., copying a rebuilt `wine64-preloader`)
2. Swap the `lib/wine`