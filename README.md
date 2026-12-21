<div align="center">

# ✦ Luxury Downloader

**A CLI installer for Debian, Ubuntu & Arch Linux.**

[![Version](https://img.shields.io/badge/version-2.6.4-5865F2?style=flat-square)](https://github.com/EvR-X/LUXURY-DOWNLOADER/releases)
[![License](https://img.shields.io/github/license/EvR-X/LUXURY-DOWNLOADER?style=flat-square)](https://github.com/EvR-X/LUXURY-DOWNLOADER/blob/main/LICENSE)

</div>

---

## Features

### Applications
Installs desktop applications, including:

`Brave Origin` · `Thunderbird` · `LibreWolf` · `VLC` · `LibreOffice` · `MPV` · `RetroArch` · `And more`

### Terminal Utilities
Provides command-line tools such as:

`btop` · `htop` · `Fastfetch` · `Cava` · `And more`

### Drivers & Firmware
- GPU and CPU drivers.
- Firmware packages.
- NVIDIA Open, DKMS, and legacy drivers on Arch Linux.

### AUR Helpers
- Automatic setup of AUR helpers.
- Supports **Yay** and **Paru**.

### Ubuntu Integration
- Installs and configures Bazaar on supported Ubuntu systems.

### Software Management
- Tracks software installed through Luxury.
- Uninstalls tracked applications and utilities.
- Supports tracked source builds with rollback and cleanup.

### System Updates
- Updates the system.
- Updates Luxury Downloader itself.

---

## Interface

A compact main menu keeps navigation simple, while dedicated pages organize applications, utilities, drivers, and management options.

```text
╭──────────────────────────────────────────────────╮
│              ✦ Luxury Downloader                                                  │
╰──────────────────────────────────────────────────╯
X.Y.Z · Ubuntu 26.04.1 LTS · debian · x86_64

  [1] Apps
  [2] Terminal Utilities
  [3] Drivers & Firmware
  [4] AUR Helpers
  [5] Install Bazaar
  [6] Update System
  [7] Uninstall [Apps/Utilities]

  [Q] Exit
```

App and utility menus share the installer's internal registries, keeping available options synchronized with supported software.

---

## Installation

```bash
curl -fsSL https://raw.githubusercontent.com/EvR-X/LUXURY-DOWNLOADER/main/luxury.sh | bash
```

## Commands

| Command | Description |
|:--|:--|
| `luxury` | Open the main menu |
| `luxury update` | Update Luxury Downloader |
| `luxury uninstall` | Remove Luxury Downloader |
| `luxury --version` | Show the current version |
| `luxury --help` | Show help information |
