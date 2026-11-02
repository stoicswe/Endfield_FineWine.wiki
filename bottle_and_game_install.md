# Endfield_FineWine – Installation Guide

This document describes how to install **Endfield_FineWine**, a compatibility‑toolkit for running *Arknights: Endfield* on Apple‑Silicon macOS (and other platforms) via a patched CrossOver Wine build.  

> **Note:** The project is primarily a Python‑based tool that wraps the CrossOver Wine build and provides scripts for deployment. All installation methods below assume you have a working Python 3.9+ environment.

---

## 1. System Requirements & Prerequisites

| Requirement | Minimum | Recommended |
|-------------|---------|-------------|
| **OS** | Windows 10 / 11, macOS 12 (Monterey) or later, Ubuntu 20.04 + (or any recent Linux distro) | macOS 13 (Ventura) or newer, Windows 11, Ubuntu 22.04 LTS |
| **CPU** | 4‑core (Intel/AMD) | 8‑core (Apple Silicon M1/M2/M3, Intel i7‑12700K or AMD Ryzen 7) |
| **RAM** | 8 GB | 16 GB+ (especially for macOS builds) |
| **Disk Space** | 2 GB (install) + 5 GB (build artefacts) | 10 GB+ (to keep build caches) |
| **Python** | 3.9 | 3.11+ (recommended) |
| **Git** | 2.30+ | 2.40+ |
| **pip** | 22.0+ | 23.3+ |
| **Optional** | `conda` (Miniconda/Anaconda) | 23.9+ |
| **Other** | `git-lfs` (for large binary assets) | 3.4+ |

### macOS‑specific notes

- **Rosetta 2** is required on Intel Macs (install via `softwareupdate --install-rosetta`).  
- On Apple‑Silicon you can run natively; no Rosetta needed.  
- Ensure you have at least **24 GB** of free disk space for the CrossOver build artefacts.

### Windows‑specific notes

- Run the installer **as Administrator**.  
- If you use PowerShell, enable script execution: `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`.

### Linux‑specific notes

- Install required system packages (see Section 2).  
- Use `sudo` for package manager commands (apt, dnf, pacman, etc.).  

---

## 2. Dependency Installation

Below are the core Python dependencies. Adjust versions as needed for your environment.

```bash

# Create a fresh virtual environment (recommended)

python -m venv endfield-finewine-env
source endfield-finewine-env/bin/activate   # Windows: endfield-finewine-env\Scripts\activate

# Upgrade pip and install core dependencies

pip install --upgrade pip setuptools wheel
pip install numpy pandas tqdm requests beautifulsoup4 lxml
```python

### macOS

```bash

# Homebrew (recommended)

brew install git python@3.11 openssl@3

# If you use conda:

conda create -n endfield-finewine python=3.11 -y
conda activate endfield-finewine
```python

### Windows

```powershell

# Install Python from python.org (adds to PATH)

# Then:

python -m venv endfield-finewine-env
.\endfield-finewine-env\Scripts\activate
python -m pip install --upgrade pip setuptools wheel
pip install numpy pandas tqdm requests beautifulsoup4 lxml
```python

### Linux (Ubuntu/Debian example)

```bash
sudo apt update
sudo apt install -y git python3 python3-venv python3-pip build-essential libssl-dev libffi-dev
python3 -m venv endfield-finewine-env
source endfield-finewine-env/bin/activate
pip install --upgrade pip setuptools wheel
pip install numpy pandas tqdm requests beautifulsoup4 lxml
```python

> **Tip:** If you prefer `conda`, create a new environment and install the same packages via `conda install` or `pip` inside the environment.

---

## 3. Installation Methods

### 3.1. pip (stand‑alone)

1. **Clone the repository** (replace `YOUR_REPO_URL` with the actual URL).  

   ```bash
   git clone https://github.com/stoicswe/Endfield_FineWine.git
   cd Endfield_FineWine
```python

2. **Create and activate a virtual environment** (see Section 2).  

3. **Install the package in editable mode** (so you can modify scripts later).  

   ```bash
   pip install -e .
```python

4. **Run the verification script** (provided in the repo).  

   ```bash
   python -m endfield_finewine.verify
```python

### 3.2. conda (cross‑platform)

1. **Create a new conda environment**  

   ```bash
   conda create -n endfield-finewine python=3.11 -y
   conda activate endfield-finewine
```python

2. **Install the package**  

   ```bash
   pip install -e .
```python

3. **Verify** (same as pip).  

> **Why conda?** It handles binary dependencies (e.g., `numpy`, `pandas`) on Windows and macOS more reliably than `pip` alone.

### 3.3. Source (manual build)

If you need to compile the CrossOver Wine build yourself (rare, but possible):

```bash

# 1. Install the CrossOver build prerequisites (see Section 2)

# 2. Follow the official CrossOver build guide (https://www.codeweavers.com/crossover/build)

# 3. After the build finishes, copy the patched Wine into the CrossOver app bundle

# (see scripts/swap-into-crossover.sh in the repo)

# 4. Finally install the Python package as in 3.1 or 3.2

```python

> **Caution:** The CrossOver build is time‑consuming (≈30 min on an M1/M2 Mac) and requires a licensed CrossOver copy.

---

## 4. Platform‑Specific Instructions

### 4.1. Windows

1. **Install Python** (download the Windows installer from python.org).  
2. **Open PowerShell as Administrator** and run:

   ```powershell
   git clone https://github.com/stoicswe/Endfield_FineWine.git
   cd Endfield_FineWine
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install --upgrade pip
   pip install -e .
```python

3. **Run verification**  

   ```powershell
   python -m endfield_finewine.verify
```python

### 4.2. macOS

1. **Install Homebrew** (if not present):  

   ```bash
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```python

2. **Install dependencies**  

   ```bash
   brew install git python@3.11 openssl@3

# optional: brew install --cask java   # if the script needs Java

```python

2. **Create a virtual environment**  

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install --upgrade pip
   pip install -e .
```python

3. **Verify**  

   ```bash
   python -m endfield_finewine.verify
```python

4. **Optional – use Rosetta 2** (only on Intel Macs):  

   ```bash
   softwareupdate --install-rosetta --agree-to-license
```python

### 4.3. Linux

```bash

# 1. Install system packages

sudo apt update && sudo apt install -y git python3 python3-venv python3-pip build-essential libssl-dev libffi-dev

# 2. Create a virtual environment

python3 -m venv .venv
source .venv/bin/activate

# 2. Install Python dependencies

pip install --upgrade pip setuptools wheel
pip install numpy pandas tqdm requests beautifulsoup4 lxml

# 3. Clone and install the package

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
pip install -e .
```python

5. **Run verification**  

   ```bash
   python -m endfield_finewine.verify
```python

---

## 5. Verification Steps

After installation, confirm that the tool works:

```bash

# Verify version and basic functionality

python -c "import endfield_finewine, sys; print('Endfield_FineWine', endfield_finewine.__version__)"

# Run the built‑in sanity check

python -m endfield_finewine.verify
```python

You should see output similar to:

```python
✅ Endfield_FineWine version 1.2.3
✅ All checks passed.
```text

If the verification script exits with a non‑zero status, consult the **Troubleshooting** section.

---

## 6. Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `pip` command not found | Python not on PATH | Re‑run the installer, ensure the Python installation directory is in your `PATH`. |
| `Permission denied` when running scripts | Missing execute permission on macOS/Linux | `chmod +x endfield_finewine.verify` (macOS/Linux) or run PowerShell as Administrator (Windows). |
| `ImportError: No module named 'numpy'` | Missing dependency | Re‑install dependencies: `pip install -r requirements.txt` (if a `requirements.txt` exists). |
| `PermissionError` while writing to `~/.config/...` (macOS) | Quarantine / SIP blocks | Run `xattr -d com.apple.quarantine <path>` on the relevant folder, or disable SIP temporarily (not recommended). |
| `wine: command not found` (when running verification) | CrossOver Wine not installed or not on PATH | Install CrossOver 26.2+ from https://www.codeweavers.com/crossover and ensure `wine` is reachable (`which wine`). |
| `ERROR: Cannot find a suitable compiler` (Linux) | Missing `build-essential` or `gcc` | `sudo apt install build-essential` and retry. |
| `ModuleNotFoundError: No module named 'ctypes'` (Windows) | Incomplete Python install | Re‑install Python using the official installer and ensure “Add Python to PATH” is checked. |

### Common macOS Issues

- **Rosetta 2 not installed** → `softwareupdate --install-rosetta --agree-to-license` then retry.  
- **SIP (System Integrity Protection) blocks** → the script may fail to write to the CrossOver bundle. Use the **Automated Setup** script (`./scripts/automated-setup.sh`) which handles the necessary `xattr` removal.  

### Common Windows Issues

- **Antivirus/Windows Defender** may quarantine the `Endfield_FineWine` folder. Add an exclusion for the project directory.  
- **Python path issues** – ensure the virtual‑env `Scripts` folder is activated before running any command.

---

## 6. Docker (Not applicable)

> **Note:** The Endfield_FineWine project does **not** provide an official Docker image. Building a container would require bundling the CrossOver Wine build, which is outside the scope of the current documentation. Use a native installation instead.

---

## 7. Related Documentation

- **Installation README** – `README.md` in the repository (contains additional tips).  
- **CrossOver Build Guide** – https://www.codeweavers.com/crossover/build  
- **XXMI Launcher Documentation** – https://github.com/SpectrumQT/XXMI-Launcher#installation  
- **Endfield_FineWine Verification Script** – `scripts/verify.sh` (optional helper).  

---

### Quick‑Start Summary (macOS example)

```bash

# 1️⃣ Install Homebrew (if missing)

brew install git python@3.11

# 2️⃣ Clone & set up a virtual environment

git clone https://github.com/stoicswe/Endfield_FineWine.git
cd Endfield_FineWine
python3 -m venv .venv
source .venv/bin/activate

# 3️⃣ Install dependencies & the package

pip install --upgrade pip
pip install -e .

# 4️⃣ Verify the installation

python -m endfield_finewine.verify
```python

You should now be ready to run the CrossOver‑patched build and launch *Arknights: Endfield* with the FineWine compatibility patches. Happy gaming! 🎮
