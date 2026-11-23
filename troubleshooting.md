# Endfield_FineWine Troubleshooting Documentation

## Table of Contents

1. [Installation & Setup Issues](#1-installation--setup-issues)
2. [Anti-Cheat (ACE) Issues](#2-anti-cheat-ace-issues)
3. [Graphics & Backend Configuration](#3-graphics--backend-configuration)
4. [Launcher & Game Launch Issues](#4-launcher--game-launch-issues)
5. [Performance & Memory Issues](#5-performance--memory-issues)
6. [Debug Logging & Diagnostics](#6-debug-logging--diagnostics)
7. [Configuration & Environment Issues](#7-configuration--environment-issues)
8. [System Requirements Troubleshooting](#8-system-requirements-troubleshooting)
9. [Integration & Compatibility Issues](#9-integration--compatibility-issues)
10. [Escalation & Support](#10-escalation--support)

---

## 1. Installation & Setup Issues

### CrossOver Version Mismatch

- **Problem**: "CrossOver.app is version X, expected 26.3"
- **Solution**: Install CrossOver 26.3 specifically. The swapped modules must match the build's Wine 11.0 ABI.
- **Reference**: `installation.md` §1, `05-swapping-into-crossover.md`

### Rosetta 2 Not Installed

- **Problem**: Game fails to launch or shows unexpected behavior
- **Solution**: Install Rosetta 2 via terminal:
  ```bash
  softwareupdate --install-rosetta --agree-to-license
```bash
- **Reference**: `installation.md` §1, `requirements.md`

### Patched Bundle Damaged on Launch

- **Problem**: "CrossOver_Endfield_Patch is damaged and can't be opened" (repeatedly) / binaries killed with exit 137
- **Solution**:
  1. Click **Cancel** (not *Move to Trash*)
  2. Re-run `./scripts/swap-into-crossover.sh`, which re-seals the bundle
  3. If you edited files manually, re-seal: `codesign --force --sign - --preserve-metadata=entitlements /Applications/CrossOver_Endfield_Patch.app`
- **Reference**: `troubleshooting.md` §Setup & deployment, `05-swapping-into-crossover.md` → Verified recipe

### Code Signing / Quarantine Issues

- **Problem**: Bundle gets tagged with `com.apple.provenance` xattr, every binary inside SIGKILLed at exec
- **Solution**:
  - Remove quarantine: `xattr -drs com.apple.quarantine CrossOver_Endfield_Patch.app`
  - Re-seal outer bundle ad-hoc: `codesign --force --sign - --preserve-metadata=entitlements CrossOver_Endfield_Patch.app`
  - Verify: `codesign --verify --deep --strict CrossOver_Endfield_Patch.app`
- **Reference**: `05-swapping-into-crossover.md` → Verified recipe (2026-09), `project-information/05-swapping-into-crossover.md`

### Manual Module Swap Failures

- **Problem**: Manual swap steps fail or produce broken bundle
- **Solution**: Prefer the scripted approach: `./scripts/swap-into-crossover.sh` which handles rpath patching, re-signing, and verification automatically
- **Manual fallback** (if needed):
  1. Copy CrossOver: `ditto --noextattr --noqtn /Applications/CrossOver.app "$APP"`
  2. Swap 3 modules (move originals as `.cxorig` backups, copy patched versions)
  3. Add rpath: `install_name_tool -add_rpath "@loader_path/../../../lib64" "$CXR/lib/wine/x86_64-unix/ntdll.so"`
  4. Re-sign: `codesign --force --sign - --preserve-metadata=entitlements "$APP"`
  5. Verify: `codesign --verify --deep --strict "$APP" && echo "patched app verifies"`
- **Reference**:
