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

Follow the [BatoHub Quick Install guide](https://github.com/surdovvadym/BatoHub#quick-install). The current RC2 installer includes Core 0.9.8 and Custom UI 0.1.24. Back up your configuration, userdata and presets before installing. Do not force RC2 over an unsupported or modified installation.

### 2. Install the module

With games closed and Batocera running:

1. Hold **L3 + R3** for one second to open BatoHub.
2. Open **Catalog**, select **ReShade** and run its package check.
3. If the check succeeds, select **Install from GitHub** and follow the prompts.
4. Confirm the module is installed before starting a supported game.

Internet access is required to download the module. If installation reports a conflict or error, stop and retain the exact output rather than deleting files or forcing installation.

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
