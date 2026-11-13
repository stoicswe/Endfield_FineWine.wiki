# Patch and Script Reference

This page documents the **patches**, **scripts**, and **reference material** required to run **Arknights: Endfield** on an Apple Silicon Mac via a custom‑patched CrossOver Wine. It explains every step—from building the patched Wine to deploying it into CrossOver, creating the game bottle, and launching the title—so you never lose track of the critical pieces.

---

## Table of Contents

1. [Purpose](#purpose)
2. [Repository Layout](#repository-structure)
3. [Key Files](#key-files)
4. [Building the Patched Wine](#building-the-patched-wine)
  - [Option A: Patcher App (Recommended)](#option-a-patcher-app-recommended)
  - [Option B: Manual Build](#option-b-manual-build)
5. [Deploying the Patch](#deploying-the-patch)
6. [Manual Module Swap (Auditable)]  
7. [Graphics Backends](#graphics-backends)
8. [Common Issues & Fixes](#common-issues--fixes)
9. [Licensing & Ethics](#licensing--ethics)
10. [Further Documentation](#further-reading)

---

## 1. Purpose

> **What this is:** a set of **patches** to CrossOver's (LGPL) Wine, plus **scripts** and **documentation** to build and deploy them.  
> It does **NOT** contain or redistribute CrossOver, Wine, Apple's Game Porting Toolkit, or the game — you bring your own licensed copies of each.  

Running the game in an unsupported configuration may violate the Terms of Service; that risk is yours (see [LICENSE](LICENSE)).

---

## 2. Repository Layout

```text
Endfield_FineWine/
├── patches/                 # Wine patches (LGPL-2.1)
│   ├── README.md
│   ├── stage1-macos/        # Rosetta 2 signal handling fixes
│   └── stage2-dwproton/     # dw-proton ACE patches (em-backports, int3 spoof, QPC)
├── scripts/                # Build & deployment scripts
│   ├── build-wine.sh
│   ├── swap-into-crossover.sh
│   ├── create-bottle.sh
│   ├── notproton-register.sh
│   ├── launch-endfield.sh
│   └── 01-capture-failure.sh
└── patcher-app/             # FineWine Patcher GUI (SwiftPM)
```text

---

## 3. Key Files

| File | Description |
|------|-------------|
| [`patches/README.md`](patches/README.md) | Complete inventory of all patches and licensing |
| [`patches/x64/stage1-macos/`](patches/x64/stage1-macos/) | Rosetta NOP / privileged instruction fixes |
| [`patches/x64/stage2-dwproton/`](patches/x64/stage2-dwproton/) | dw-proton ACE patches (em-backports, int3 spoof, QPC timing) |
| [`scripts/build-wine.sh`](scripts/build-wine.sh) | Build custom x86_64 Wine (deps → fetch → patch → configure → build) |
| [`scripts/swap-into-crossover.sh`](scripts/swap-into-crossover.sh) | Swap patched modules into CrossOver |
| [`scripts/create-bottle.sh`](scripts/create-bottle.sh) | Create the “Arknights Endfield” bottle (Win11 64-bit, D3DMetal + DLSS + MSync) |
| [`scripts/notproton-register.sh`](scripts/notproton-register.sh)
