✦ Luxury Downloader

<p align="center">
  <a href="https://github.com/EvR-X/LUXURY-DOWNLOADER/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/EvR-X/LUXURY-DOWNLOADER?style=for-the-badge" alt="License">
  </a>
  <img src="https://img.shields.io/badge/version-2.6.4-blue?style=for-the-badge" alt="Version 2.6.4">
</p>«A unified CLI installer for Debian, Ubuntu, and Arch Linux.
Install applications, drivers, firmware, and terminal utilities through a clean, organized menu.»

---

Overview

Luxury Downloader is a command-line tool designed to simplify software installation and system management on Linux.

It automatically detects your distribution, system family, and architecture, then provides a centralized interface for installing and managing supported software.

The interface is intentionally simple: a compact main menu with dedicated sections for applications, utilities, drivers, AUR helpers, and software removal.

Features

Applications

Install a selection of desktop applications, including:

- Brave Origin
- Thunderbird
- LibreWolf
- VLC
- LibreOffice
- MPV
- RetroArch
- And more

Terminal Utilities

Access a collection of command-line tools, such as:

- btop
- htop
- Fastfetch
- Cava
- And more

Drivers & Firmware

- Installs GPU and CPU drivers.
- Installs firmware packages.
- Supports NVIDIA Open, DKMS, and legacy drivers on Arch Linux.

Arch Linux Support

- Sets up AUR helpers.
- Supports both Yay and Paru.

Ubuntu Integration

- Installs and configures Bazaar on supported Ubuntu systems.

Software Management

- Safely tracks software installed through Luxury Downloader.
- Allows tracked applications and utilities to be uninstalled.
- Supports tracked source builds.
- Includes rollback and cleanup for supported source builds.

System & Tool Updates

- Updates the Linux system.
- Updates Luxury Downloader itself.

---

Interface

The main menu stays intentionally short, keeping the most important options accessible without overwhelming the user.

╭──────────────────────────────────────────────────╮
│              ✦ Luxury Downloader                 │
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

App and utility menus use the same internal registries as the installer, keeping available options synchronized with the software Luxury actually supports.

---

Installation

Run the following command in your terminal:

curl -fsSL https://raw.githubusercontent.com/EvR-X/LUXURY-DOWNLOADER/main/luxury.sh | bash

Usage

Once installed, use the "luxury" command to access the available features.

Command| Description
"luxury"| Open the main menu
"luxury update"| Update Luxury Downloader
"luxury uninstall"| Remove Luxury Downloader
"luxury --version"| Show the current version
"luxury --help"| Display the help information

---

Supported Distributions

- Debian
- Ubuntu
- Arch Linux

Luxury automatically detects the distribution, family, and system architecture.

---

<p align="center">
  <strong>✦ Luxury Downloader</strong><br>
  <sub>A simpler way to manage your Linux software.</sub>
</p>