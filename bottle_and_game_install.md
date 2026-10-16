# Endfield_FineWine Installation Guide

Comprehensive guide to installing and running Arknights: Endfield on Apple Silicon Macs using the Endfield_FineWine patched CrossOver Wine.

## Overview

Endfield_FineWine provides compatibility patches for CrossOver Wine to enable Arknights: Endfield to run on Apple Silicon Macs. The solution combines:
- Rosetta 2 signal handling fixes for VMProtect/TenProtect compatibility
- dw-proton anti-cheat patches for ACE (Anti-Cheat Expert) compatibility
- Graphics translation optimizations for D3DMetal/DXMT backends

This guide covers multiple installation methods, system requirements, and step-by-step instructions to get the game running.

## System Requirements

| Component | Requirement |
|-----------|-------------|
| **Mac** | Apple Silicon (M-series chip). Intel Macs are **not supported**. |
| **macOS** | 15 (Sequoia) or newer. Tested on macOS 27.0 and 26.5. |
| **Rosetta 2** | Required. Install via: `softwareupdate --install-rosetta --agree-to-license` |
| **CrossOver** | **Version 26.3** specifically (licensed). Must match the Wine 11.0 ABI. |
| **Development Tools** | Xcode Command Line Tools (`xcode-select --install`) |
| **Package Manager** | Homebrew ([brew.sh](https://brew.sh)) |
| **Disk Space** | ~5 GB for build tree |
| **Build Time** | ~20-60 minutes (varies by Mac model) |
| **Game License** | Licensed copy of Arknights: Endfield (obtained separately) |
| **Recommended** | Apple Game Porting Toolkit 4 (GPTK4) for optimal performance |

> **Note**: MacBook Air models are **not recommended** due to lack of active cooling, which can cause thermal throttling during extended gameplay.

## Installation Methods

Endfield_FineWine offers two primary installation methods:

### 1. Source-Based Installation (Command Line)

Recommended for users comfortable with Terminal. Provides full control and auditability of the build process.

### 2. GUI-Based Installation (FineWine Patcher.app)

User-friendly alternative that automates the build and deployment process without requiring Terminal commands.

Both methods produce the same end result: a patched CrossOver application (`CrossOver_Endfield_Patch.app`) and a launcher alias (`Arknights Endfield.app`).

---

## Method 1: Source-Based Installation

### Step 1: Install Prerequisites

```bash

# Install Xcode Command Line Tools

xcode-select --install

# Install Homebrew (if not already installed)

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Add Homebrew to your PATH (Apple Silicon)

echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"

# Install required dependencies

brew install bison mingw-w64 meson pkg-config
```bash

### Step 2: Clone the Repository

```bash

# Clone the repository
