<p align="center">
  <img src="reshade-banner.jpg" alt="BatoHub ReShade — Enhance your games. Rediscover the classics." width="100%">
</p>

<h1 align="center">BatoHub ReShade</h1>
<p align="center"><b>Enhance your games. Rediscover the classics.</b><br>Gamepad-friendly post-processing for Batocera.</p>

<p align="center">
  <a href="https://github.com/surdovvadym/BatoHub-ReShade/releases/tag/v0.8.4.0"><img alt="Release 0.8.4.0" src="https://img.shields.io/badge/Release-0.8.4.0-A855F7?style=flat-square&amp;labelColor=171F24"></a>
  <img alt="Platform Batocera" src="https://img.shields.io/badge/Platform-Batocera-A5B4BD?style=flat-square&amp;labelColor=171F24">
  <a href="THIRD_PARTY_NOTICES.md"><img alt="Licensing and credits" src="https://img.shields.io/badge/Licensing-Notices-A855F7?style=flat-square&amp;labelColor=171F24"></a>
</p>
<p align="center">
  <a href="https://github.com/surdovvadym/BatoHub"><b>Get BatoHub</b></a> &nbsp;·&nbsp;
  <a href="#installation">Installation</a> &nbsp;·&nbsp;
  <a href="https://github.com/surdovvadym/BatoHub-ReShade/releases/tag/v0.8.4.0">Release notes</a> &nbsp;·&nbsp;
  <a href="https://github.com/surdovvadym/BatoHub-ReShade/issues">Report an issue</a>
</p>

---

BatoHub ReShade is an independent shader management module for the [BatoHub](https://github.com/surdovvadym/BatoHub) extension platform. It integrates post-processing controls into a controller-friendly interface for compatible Gamescope-based Batocera sessions.

## Features

| | |
| :--- | :--- |
| **Color correction** | Real-time color adjustments and advanced color controls. |
| **Sharpening** | AMD FidelityFX CAS. |
| **Lighting** | Bloom effects. |
| **Color grading** | LUT-based looks. |
| **Anti-aliasing** | FXAA 3.11 and SMAA. |
| **Cinematic & retro** | Motion blur, retro effects and combined shader configurations. |
| **Presets** | Global and per-game presets, with automatic shader activation. |
| **Controller interface** | Compact and full-size views. |

## Installation

> [!IMPORTANT]
> This is a BatoHub module, not a standalone installer for the upstream ReShade project. Do not unpack the module ZIP over an existing installation manually.

### 1. Install BatoHub

If BatoHub RC2 is already installed, skip to step 2. Otherwise, the RC2 installer includes Core 0.9.8 and Custom UI 0.1.24. It is a public preview. Back up your configuration, userdata and presets before installing. Do not force RC2 over an unsupported or modified installation.

<details>
<summary><b>Install BatoHub directly from GitHub via SSH or local console</b></summary>

#### Open a Batocera shell (choose one method)

**Option A — SSH from another computer (recommended)**

Connect your computer and Batocera to the same local network. Make sure SSH is enabled in Batocera and find its IP address in Network Settings. Open Windows PowerShell, Windows Terminal, or a Linux/macOS terminal and connect:

```bash
ssh root@batocera.local
```

If the hostname does not resolve, use the actual IP address of your Batocera machine (example only):

```bash
ssh root@192.168.1.100
```

Authenticate with your Batocera root password (the factory default is `linux` if unchanged). Verify the host identity when connecting for the first time. Password entry may not display any characters. Use a unique root password and do not expose SSH to the public internet.

**Option B — Local console on Batocera**

Connect a keyboard directly to the Batocera machine. On supported systems, press **Ctrl + Alt + F5** to open a separate text console (TTY), then log in as `root`. A separate TTY is preferable to a graphical terminal for installation because the installer procedure stops EmulationStation. After successful installation and restart, return to the graphical session (normally **Ctrl + Alt + F2**). Console shortcuts may vary by Batocera version/platform.

See the [Batocera SSH and local terminal guide](https://wiki.batocera.org/access_the_batocera_via_ssh) for details.

Both methods lead to the Batocera shell. The following commands run **on Batocera**, not in the Windows shell before connecting. Keep the SSH or TTY session open until the installation finishes.

#### Download and verify from GitHub

Close running games, BatoHub and the system Control Center; leave EmulationStation running for this step. Internet access and `curl`, `sha256sum` and Python 3 are required. Run in the **Batocera root shell** (SSH or local TTY).

```bash
mkdir -p /userdata/backups/batohub-rc2 && \
cd /userdata/backups/batohub-rc2 && \
curl -fL -O https://github.com/surdovvadym/BatoHub/releases/download/v0.2.0-rc2/batohub-0.2.0-rc2.pyz && \
curl -fL -O https://github.com/surdovvadym/BatoHub/releases/download/v0.2.0-rc2/batohub-0.2.0-rc2.pyz.sha256 && \
sha256sum -c batohub-0.2.0-rc2.pyz.sha256 && \
python3 -B batohub-0.2.0-rc2.pyz verify && \
python3 -B batohub-0.2.0-rc2.pyz check
```

**Proceed with a fresh installation only if every check succeeds and the installer reports `MODE: FRESH`.** Investigate unexpected files or hotkey conflicts; do not delete them blindly. For an existing RC1 installation, see the [BatoHub migration guide](https://github.com/surdovvadym/BatoHub#advanced-management).

#### Install BatoHub

In the same Batocera root shell (SSH or local TTY), with games and menus closed, run:

```bash
cd /userdata/backups/batohub-rc2 && \
/etc/init.d/S31emulationstation stop && \
python3 -B batohub-0.2.0-rc2.pyz install && \
/etc/init.d/S31emulationstation start
```

If an operation fails, save the exact output and investigate before retrying. EmulationStation may remain stopped. Do not delete recovery data.

After a successful restart, you may close SSH or return from the local TTY to the graphical session.

The exact direct-download sequence and the separate local TTY workflow have not been independently tested on live Batocera. See the [full BatoHub Quick Install guide](https://github.com/surdovvadym/BatoHub#quick-install) for manual transfer, migration, removal and preview restrictions.

</details>

### 2. Install the module

With games closed and Batocera running:

1. Hold **L3 + R3** for one second to open BatoHub.
2. Open **Catalog**, select **ReShade** and run its package check.
3. If the check succeeds, select **Install from GitHub** and follow the prompts.
4. Confirm the module is installed before starting a supported game.

The terminal steps above install BatoHub itself. ReShade is installed separately through the BatoHub catalog; this is the live-tested public installation path. Do not manually extract the ReShade ZIP into system directories. Internet access is required to download the module. If installation reports a conflict or error, stop and retain the exact output rather than deleting files or forcing installation.

### 3. Play and customize

Launch a compatible game. Open BatoHub with the controller shortcut and select the ReShade controls. Enable effects, adjust settings and save presets through the module interface. The actual available controls depend on the running session and supported shader configuration.

## Module management

| Operation | Purpose |
| :--- | :--- |
| Archive | Reversibly remove the module software. |
| Restore | Return an archived module using BatoHub. |
| Remove, keep presets | Permanently remove module software while retaining user presets. |
| Remove with presets | Remove module software and presets. Back up first. |

Close running games before managing module packages. Use the manager's checks and prompts. Do not delete recovery archives manually. Module update and rollback infrastructure is available where compatible packages and valid transaction states permit it; this does not imply that every future release can be installed automatically.

## Compatibility & validation

| Component | Live-tested configuration |
| :--- | :--- |
| BatoHub installer | 0.2.0 RC2 Candidate 07 |
| BatoHub Core | 0.9.8 |
| Custom UI | 0.1.24 |
| ReShade module | 0.8.4.0 |
| Environment | Developer's x86_64 Batocera system with NTFS userdata |

The same ReShade module was also used with the developer's Integration 06 setup. The RC2 live test verified installation from GitHub, package integrity, in-game effects in a PS2 test session, compact and full-size views, preset saving, archiving and restoration.

> [!WARNING]
> Compatibility with every emulator, GPU, driver or Batocera version is not established. Effects can affect performance. Core updates and rollback are intentionally blocked while modules are installed or archived in RC2. See [BatoHub RC2 release notes](https://github.com/surdovvadym/BatoHub/releases/tag/v0.2.0-rc2) for full preview restrictions.

## Downloads & integrity

[ReShade 0.8.4.0](https://github.com/surdovvadym/BatoHub-ReShade/releases/tag/v0.8.4.0) is distributed independently. Use the BatoHub catalog for installation.

<details>
<summary>Published package SHA-256</summary>

```text
7da17507fa4acf64230f0d641a7d7b521a35038557e10a9b30b2dc14ef7ef9b5
```

Package: `batohub-reshade-0.8.4.0.zip`.

</details>

## Project ecosystem

| Repository | Purpose |
| :--- | :--- |
| [BatoHub](https://github.com/surdovvadym/BatoHub) | Core and installer |
| [BatoHub-CustomUI](https://github.com/surdovvadym/BatoHub-CustomUI) | Controller-friendly graphical interface |
| [BatoHub-Catalog](https://github.com/surdovvadym/BatoHub-Catalog) | Module catalog |

## License & acknowledgments

Original BatoHub contributions are licensed under the [MIT License](LICENSE). Third-party shaders, assets and code retain their respective licenses and copyright notices. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for the original authors, upstream projects and applicable license terms.

The header artwork is promotional artwork, not an in-game before/after comparison.

---

*BatoHub is an independent community project and is not affiliated with the official Batocera or ReShade projects.*

Copyright © 2026 Vadym Surdov
