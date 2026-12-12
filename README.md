<div align="center">

<img src="Taurrent-Images/logo.png" alt="TAURRENT Logo" width="240" />

# TAURRENT

**Minimalist File Server, Remote Peer-to-Peer Sharing & Smart Media Preview Platform for Windows**

![Version](https://img.shields.io/badge/Version-1.0.0-000000?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-000000?style=for-the-badge)
![Distribution](https://img.shields.io/badge/Distribution-Setup%20Installer%20Only-000000?style=for-the-badge)
![License](https://img.shields.io/badge/License-Proprietary-1a1a1a?style=for-the-badge)

</div>

---
**Vist: https://taurrent.dpdns.org/**
## Overview

**TAURRENT** is a proprietary, closed-source Windows desktop application engineered for fast, direct device-to-device file sharing without cloud upload limits. When you share files or folders, your computer acts as a direct **File Server** accessible locally and remotely using an 8-character **Instant Code** (`XXXX-XXXX`) or a **Direct File Server URL** (`http://.../share/<CODE>`). TAURRENT also supports **Magnet Links**, **`.torrent`** files, automatic **Smart Video vs. File** detection, and built-in **new-version update notifications**.

> **Important Distribution Notice**
> TAURRENT is **not** an open-source project. Source code is not publicly available or licensed for building from source. End users may only download and run the official standalone Windows installer (`Taurrent-Setup.exe`).

---

## Download & Installation

No external runtimes, configuration, or additional project files are required.

1. Download **`Taurrent-Setup.exe`** from the **Releases** section (or directly via [`Taurrent-Setup.exe`](Taurrent-Setup.exe)).
2. Double-click **`Taurrent-Setup.exe`** to install TAURRENT automatically onto your Windows PC.
3. Launch **Taurrent** anytime from the **Desktop** or **Start Menu** shortcut created during setup.
4. When prompted by **Windows Firewall**, allow access on Private and Public networks so direct File Server and remote peer connections work cleanly across computers.

### System Requirements

| Requirement | Specification |
| :--- | :--- |
| **Operating System** | Windows 10 or Windows 11 (64-bit) |
| **Network** | Active internet or local network connection for peer & remote server discovery |
| **Storage** | ~350 MB free space for installation + storage for received files |
| **Default Downloads Folder** | `C:\Users\<YourUser>\Downloads\TaurrentFiles` |

---

## Core Capabilities

- **Sharing Device as a File Server:** Dropping any file or folder turns your PC into a direct HTTP File Server with byte-range streaming, a clean browser download portal (`/share/<CODE>`), and automatic router port discovery — while simultaneously enabling encrypted remote code rendezvous and peer tunneling for computers on separate networks.
- **Instant Code & Server URL Sharing:** Generate an 8-character Instant Share Code (`XXXX-XXXX`), a scannable QR code, and a copyable Direct File Server URL with live upload speed and connected peer counters.
- **Remote & Local Receiving:** Download from another PC using its **Instant Code**, **File Server URL**, **Magnet Link** (`magnet:?xt=urn:btih:...`), or **`.torrent`** file.
- **Smart Video vs. File Detection:** Automatically inspects incoming transfers and displays the **Play Video** button exclusively when playable video content is detected. Non-video transfers (archives, documents, installers, images) remain clean, download-only transfers.
- **Instant Media Preview:** Stream video transfers directly inside the built-in cinema player within seconds while downloading continues in the background, complete with speed controls, keyboard shortcuts, and an **Open External** handoff option.
- **All-File Received Library:** Automatically indexes downloaded content in `Downloads\TaurrentFiles` with category filter pills (`All Files`, `Videos`, `Documents`, `Archives`, `Other`), real-time search, and 1-click P2P re-sharing.
- **Automatic Update Notifications:** Periodically checks your configured release source (and manually via **Settings → Software Updates**) to alert you inside the dashboard, sidebar badge, and Windows notifications whenever a newer `Taurrent-Setup.exe` version is released.
- **Pure White & Black Interface:** High-contrast monochrome workspace designed for distraction-free transfers and smooth navigation.

---

## Interface Preview

| File Server & Instant Code Sharing | Receive & Download (Code, URL & Magnet) |
| :---: | :---: |
| ![Share Files](Taurrent-Images/01-share-files.png) | ![Receive and Download](Taurrent-Images/02-receive-download.png) |

| Active Transfers | Received Files Library |
| :---: | :---: |
| ![Active Transfers](Taurrent-Images/03-transfers.png) | ![Received Files](Taurrent-Images/04-received-files.png) |

| File Server & Update Notification Banner | Software Updates Configuration |
| :---: | :---: |
| ![Settings and Update Banner](Taurrent-Images/06-settings.png) | ![Software Updates](Taurrent-Images/08-updates-settings.png) |

---

## User Manual

A full 10-page illustrated guide covering installation, File Server sharing, remote Instant Code transfers, Magnet/`.torrent` downloads, Smart Video detection, keyboard shortcuts, Software Updates, and troubleshooting is included alongside the installer:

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
