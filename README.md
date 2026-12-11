<div align="center">

<img src="Taurrent-Images/logo.png" alt="TAURRENT Logo" width="240" />

# TAURRENT

**Minimalist Peer-to-Peer File Sharing & Smart Media Preview Platform for Windows**

![Version](https://img.shields.io/badge/Version-1.0.0-000000?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-000000?style=for-the-badge)
![Distribution](https://img.shields.io/badge/Distribution-Setup%20Installer%20Only-000000?style=for-the-badge)
![License](https://img.shields.io/badge/License-Proprietary-1a1a1a?style=for-the-badge)

</div>

---

## Overview

**TAURRENT** is a proprietary, closed-source Windows desktop application engineered for fast, direct device-to-device file sharing without cloud upload limits. Drop any file or folder to generate an 8-character **Instant Code** (`XXXX-XXXX`), download via **Magnet Links** or **`.torrent`** files, and preview video transfers immediately while background downloading continues.

> **Important Distribution Notice**
> TAURRENT is **not** an open-source project. Source code is not publicly available or licensed for building from source. End users may only download and run the official standalone Windows installer (`Taurrent-Setup.exe`).

---

## Download & Installation

No external runtimes, configuration, or additional project files are required.

1. Download **`Taurrent-Setup.exe`** from the **Releases** section (or directly via [`Taurrent-Setup.exe`](Taurrent-Setup.exe)).
2. Double-click **`Taurrent-Setup.exe`** to install TAURRENT automatically onto your Windows PC.
3. Launch **Taurrent** anytime from the **Desktop** or **Start Menu** shortcut created during setup.

### System Requirements

| Requirement | Specification |
| :--- | :--- |
| **Operating System** | Windows 10 or Windows 11 (64-bit) |
| **Network** | Active internet or local network connection for peer discovery |
| **Storage** | ~200 MB free space for installation + storage for received files |
| **Default Downloads Folder** | `C:\Users\<YourUser>\Downloads\TaurrentFiles` |

---

## Core Capabilities

- **Instant Code P2P Sharing (`XXXX-XXXX`):** Select or drag-and-drop any file or folder to generate a unique 8-character Instant Share Code and scannable QR code for direct peer-to-peer transfer.
- **Magnet Link & `.torrent` Downloads:** Paste `magnet:?xt=urn:btih:...` links or drop `.torrent` files directly into the **Receive & Download** view.
- **Smart Video vs. File Detection:** Automatically inspects incoming transfers and displays the **Play Video** button exclusively when playable video content is detected. Non-video transfers (archives, documents, installers, images) remain clean, download-only transfers.
- **Instant Media Preview:** Stream video transfers directly inside the built-in cinema player within seconds while downloading continues in the background, complete with speed controls, keyboard shortcuts, and an **Open External** handoff option.
- **All-File Received Library:** Automatically indexes downloaded content in `Downloads\TaurrentFiles` with category filter pills (`All Files`, `Videos`, `Documents`, `Archives`, `Other`), real-time search, and 1-click P2P re-sharing.
- **Pure White & Black Interface:** High-contrast monochrome workspace designed for distraction-free transfers and smooth navigation.

---

## Interface Preview

| Share Files (Instant Code) | Receive & Download (Smart Detection) |
| :---: | :---: |
| ![Share Files](Taurrent-Images/01-share-files.png) | ![Receive and Download](Taurrent-Images/02-receive-download.png) |

| Active Transfers | Received Files Library |
| :---: | :---: |
| ![Active Transfers](Taurrent-Images/03-transfers.png) | ![Received Files](Taurrent-Images/04-received-files.png) |

| Media Preview Player | Settings & Storage |
| :---: | :---: |
| ![Media Preview](Taurrent-Images/05-media-preview.png) | ![Settings](Taurrent-Images/06-settings.png) |

---

## User Manual

A full 10-page illustrated guide covering installation, Instant Code sharing, Magnet/`.torrent` downloads, Smart Video detection, keyboard shortcuts, settings, and troubleshooting is included alongside the installer:

- **[TAURRENT User Manual (PDF)](Taurrent-User-Manual.pdf)**

### Player Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `Space` | Play / Pause video |
| `F` | Toggle Fullscreen |
| `M` | Mute / Unmute audio |
| `Left` / `Right` | Seek backward / forward 5 seconds |
| `Up` / `Down` | Increase / decrease volume by 10% |
| `Esc` | Close active modal dialogs |

---

## Supporting Development

If you find **TAURRENT** useful, you can support ongoing development directly from inside the application via the **Buy Me a Coffee** button in the top titlebar or sidebar footer (UPI QR support starting at a minimum contribution of **₹100**).

<div align="center">
  <img src="Taurrent-Images/07-buy-coffee.png" alt="Buy Me a Coffee Support Modal" width="600" />
</div>

---

## Proprietary License & Acceptable Use

**Copyright © TAURRENT. All Rights Reserved.**

- **Closed-Source Software:** TAURRENT is proprietary software. Users are granted permission solely to download and install the official **`Taurrent-Setup.exe`** installer on Windows systems for personal or authorized internal use.
- **Restrictions:** Decompiling, reverse engineering, modifying, repackaging, or redistributing the application binaries or assets without explicit written authorization is strictly prohibited.
- **Lawful Use:** TAURRENT is intended exclusively for transferring and previewing lawful, authorized, and properly licensed files. Users are solely responsible for all content shared or downloaded through the application.
