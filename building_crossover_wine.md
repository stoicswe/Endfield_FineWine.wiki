# Building CrossOver Wine from Source

> **Engineering Reference** - Endfield_FineWine Wiki  
> *Source area: `build-from-source` (re-researched). Reliability: **high on mechanism, medium on exact v25 flags**.*

This document provides comprehensive instructions for building a custom patched Wine from CrossOver source code on Apple Silicon Macs, specifically tailored for running Arknights: Endfield through the Endfield_FineWine project.

## ⚠️ Important Notes

- The exact flag strings in this document were reconstructed via summarization — **always verify by reading `build_local.sh` and `.github/actions/configure_wine/action.yml` byte-for-byte before executing**.
- Arknights: Endfield is **64-bit only**, so we recommend building a 64-bit-only Wine to avoid the complexity of `win32on64` support.
- The DIY FOSS build produces **x86_64 (Intel) Wine binaries that run under Rosetta 2** — it is **not** a native arm64 Wine build.

## Build Viability Findings (Verified 2026-07-14)

These findings resolve earlier open questions and change the recommended build path:

1. **`cx-llvm` is no longer available** — `brew tap gcenx/wine` now provides only casks, no `cx-llvm` formula ([GabLeRoux issue #51](https://github.com/GabLeRoux/macos-crossover