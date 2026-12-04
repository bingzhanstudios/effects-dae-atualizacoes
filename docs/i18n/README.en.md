<p align="center">
  <img src="../../docs/capa.webp" alt="Safelayer Creatives©" width="100%">
</p>

<p align="center">
  <a href="https://github.com/sfl-creatives/atualizacoes/releases/latest"><img alt="Version" src="https://img.shields.io/github/v/release/sfl-creatives/atualizacoes?label=version&style=flat-square&color=c6ff00&labelColor=0b0b0c"></a>
  <a href="https://github.com/sfl-creatives/atualizacoes/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/sfl-creatives/atualizacoes/total?label=downloads&style=flat-square&labelColor=0b0b0c"></a>
  <img alt="Windows 10 | 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-informational?style=flat-square&labelColor=0b0b0c">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-AppImage%20%7C%20.deb-informational?style=flat-square&labelColor=0b0b0c">
  <img alt="macOS beta" src="https://img.shields.io/badge/macOS-beta-informational?style=flat-square&labelColor=0b0b0c">
  <img alt="Free" src="https://img.shields.io/badge/price-free-8b5cf6?style=flat-square&labelColor=0b0b0c">
</p>

<p align="center">
  <b>English</b> | <a href="README.ja.md">日本語</a> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.zh-TW.md">繁體中文</a> | <a href="README.ko.md">한국어</a> | <a href="README.es.md">Español</a> | <a href="README.fr.md">Français</a> | <a href="README.it.md">Italiano</a> | <a href="README.vi.md">Tiếng Việt</a> | <a href="../../README.md">Português</a> | <a href="README.th.md">ไทย</a> | <a href="README.tr.md">Türkçe</a>
</p>

# Welcome to the Safelayer Creatives© repository

<details>
<summary><b>Contents</b></summary>

- [What's here](#whats-here)
- [Install and run](#install-and-run)
  - [Windows](#windows)
  - [Linux](#linux)
  - [macOS (in testing)](#macos-in-testing)
  - [A specific version](#a-specific-version)
  - [Distributions](#distributions)
- [How it works](#how-it-works)
- [Updates](#updates)
- [FAQ](#faq)
- [Resources](#resources)
- [Contributing](#contributing)
- [Talk to the team](#talk-to-the-team)
- [Security](#security)
- [Code of conduct](#code-of-conduct)
- [License](#license)

</details>

## What's here

This repository holds the **installers and release notes** for Safelayer Creatives©, the free and open-source suite for creatives.

Available today is **Safelayer Cut**, the video editor: a real timeline with effects, looks and transitions on every clip, AI cutouts, automatic subtitles, translation and MP4 export with sound.

The other three apps in the suite are in the works:

- **Safelayer Stroke:** halftone, threshold, bitmap, neon, glyphs and more; exports PNG and SVG at the right size for print.
- **Safelayer Motion:** set the start and the end and the effect animates on its own; curves and video export.
- **Safelayer Mark:** brand assets, such as a 3D logo with bevel, chrome, gold and shine, spinning in a loop; exports PNG and video.

No subscription, supported by donations. Why it exists is in [our vision](https://github.com/sfl-creatives).

The installed app reads the versions published here and updates itself. The source code is open, under the GPL-3.0 license, at [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives).

> [!NOTE]
> The app is available in Portuguese, English and Spanish. The release notes and the other documents in this repository are written in Portuguese.

---

## Install and run

> [!NOTE]
> Safelayer Creatives© runs on **Windows 10 and 11** (64-bit) and **Linux** (64-bit). The **macOS** version is still in testing.

### Windows

#### Installer (recommended)

Download the installer and open it:

**[⬇ Download Safelayer Creatives© for Windows](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe)**

It installs for your user only (no administrator needed), adds a Start menu shortcut and **updates itself** with every new version. This is the way we recommend.

#### Portable

To run without installing (USB stick, a computer where you can't install), download `sfl-creatives-<version>-windows-10-e-11-portatil.exe` from the [latest version](https://github.com/sfl-creatives/atualizacoes/releases/latest) page, under **Assets**, and open it.

> [!IMPORTANT]
> The portable version **does not update itself**: it tells you when a new version is out and takes you to the download page.

### Linux

On the [latest version](https://github.com/sfl-creatives/atualizacoes/releases/latest) page, under **Assets**, pick one of the two:

#### AppImage (any distribution, recommended)

Download `sfl-creatives-<version>-linux.AppImage`, make it executable and open it:

```sh
chmod +x *-linux.AppImage
./*-linux.AppImage
```

You can also tick **Allow executing file as program** in the file properties and open it with a double click. The AppImage **updates itself**.

#### .deb (Ubuntu, Debian and derivatives)

Download `sfl-creatives-<version>-linux-ubuntu-e-debian.deb` and install it:

```sh
sudo apt install ./*-linux-ubuntu-e-debian.deb
```

The app shows up in the applications menu as **Safelayer Creatives©**. The `.deb` tells you when a new version is out, but you download and install it by hand, the same way.

### macOS (in testing)

We are testing Safelayer Creatives© on the Mac and haven't released a version for everyone yet. Download the `.zip` under **Assets** on the **[Mac test](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste)** page:

| File | For |
|---|---|
| `sfl-creatives-<version>-macos-arm64.zip` | Macs with Apple silicon (M1 and later) |
| `sfl-creatives-<version>-macos-x64.zip` | Macs with an Intel processor |

> [!TIP]
> Not sure which one you have? Click the Apple menu and **About This Mac**. **Chip Apple M…** is `arm64`; **Processor Intel** is `x64`.

Since the app isn't notarized by Apple yet, the Mac needs to allow it once:

1. Unzip the `.zip` and drag **safelayer editor** to the **Applications** folder.
2. Open **Terminal** and run:

   ```sh
   xattr -cr "/Applications/safelayer editor.app"
   ```

3. Open the app as usual.

Without Terminal: try to open the app once, go to **System Settings**, **Privacy & Security**, and click **Open Anyway**.

> [!IMPORTANT]
> On the Mac the app **does not update itself**: it tells you when a new version is out and takes you to the download page.

### A specific version

Every version is in [Releases](https://github.com/sfl-creatives/atualizacoes/releases). Open the version and download it under **Assets**.

### Distributions

| Distribution | System | Updates itself | Link |
|---|---|---|---|
| Installer | Windows 10 and 11, x64 | Yes | [Download](https://github.com/sfl-creatives/atualizacoes/releases/latest/download/safelayer-editor-instalador.exe) |
| Portable | Windows 10 and 11, x64 | No (only notifies) | [Version page](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| AppImage | Linux, x64 | Yes | [Version page](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .deb | Ubuntu, Debian and derivatives, x64 | No (only notifies) | [Version page](https://github.com/sfl-creatives/atualizacoes/releases/latest) |
| .zip (in testing) | macOS, Apple silicon or Intel | No (only notifies) | [Mac test](https://github.com/sfl-creatives/atualizacoes/releases/tag/v1.0.57-mac-teste) |

> [!TIP]
> The installer link above never changes: it always downloads the latest version. Feel free to send it to anyone who doesn't have the app yet.

---

## How it works

Each effect takes an image, a video or a text, offers fine controls and exports the result, with the preview drawn on the graphics card so editing stays light. Every video gets a light copy, made on your computer, so the preview plays and jumps without stuttering; the export always uses the original file.

Everything runs on your computer. Automatic subtitles, translation, Remove background and object cutouts use AI **on your own computer**: each model is downloaded only the first time someone uses it, and every file is checked before it runs.

Your work lives in **Projects** and saves itself on every change. When closing, the app always asks first. Closing the start screen with the X keeps the app in the system tray, near the clock; to quit for good, use **Quit**.

---

## Updates

The installed version checks for updates **when it opens, every 10 minutes and whenever you come back to the app**. When a new version is out, the **Open** button on the start screen becomes **Update**: it downloads in the background while you keep working, and then you just press **Restart**. You can turn the check off in **Settings**, **Updates**, **Check automatically**. The check talks only to GitHub, over HTTPS, and sends nothing about you.

Each version comes with notes on what changed, on the [Releases](https://github.com/sfl-creatives/atualizacoes/releases) page and inside the app.

---

## FAQ

### Windows showed "Windows protected your PC" when opening the installer

**Cause:** the installer doesn't have a digital signature yet, and SmartScreen warns about every new unsigned program.

**Solution:** click **More info** and then **Run anyway**. Always download from this repository.

### Linux won't open the AppImage

**Cause:** the file isn't executable yet, or the FUSE library, which AppImage uses, is missing.

**Solution:** run `chmod +x` on the file (see [Linux](#linux)). If it still won't open, install FUSE (on Ubuntu 22.04 and later, `sudo apt install libfuse2`) or use the `.deb`.

### The Mac says the app "is damaged" or "can't be opened"

**Cause:** the app doesn't have Apple's signature yet, and macOS blocks downloaded apps without it.

**Solution:** run the Terminal command from [macOS (in testing)](#macos-in-testing) and open it again, or use **Open Anyway** in System Settings, Privacy & Security.

### Automatic subtitles (or the AI cutout) took a while the first time

**Cause:** the first time, the app downloads the AI model and checks every file.

**Solution:** wait for it to finish; from then on it's already on your computer and opens right away.

### I used the portable version and didn't get the new version

**Cause:** the portable version doesn't update itself.

**Solution:** download the new version from the [Releases](https://github.com/sfl-creatives/atualizacoes/releases/latest) page or switch to the [installer](#installer-recommended).

---

## Resources

- [Release notes](https://github.com/sfl-creatives/atualizacoes/releases): what changed in each version.
- [Open a bug report](https://github.com/sfl-creatives/atualizacoes/issues/new/choose).

---

## Contributing

We are glad for every report and suggestion: every version comes from them.

**BEFORE opening an issue**, read the [contributing guide](../../CONTRIBUTING.md) so your report arrives with everything we need.

Want to work on the code? It lives at [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives), and that's where pull requests go.

## Talk to the team

The easiest way to reach the team is through [issues](https://github.com/sfl-creatives/atualizacoes/issues).

Open bug reports and suggestions there, but **first search whether the same issue already exists, open or closed**.

- Renato Sousa, product owner and design: [@myangdae](https://github.com/myangdae)

## Security

Don't report security flaws in a public issue. See how to report them in [SECURITY.md](../../SECURITY.md).

---

## Code of conduct

This project adopts the [Code of conduct](../../CODE_OF_CONDUCT.md) based on the Contributor Covenant.

## License

Safelayer Creatives© is **free** and **open source**, under the [GPL-3.0](../../LICENSE): you can use, study, change and share it, as long as the version you distribute is also open source and under the same license. The code is at [sfl-creatives/SFL-Creatives](https://github.com/sfl-creatives/SFL-Creatives).

What you create with the app (images, videos, animations) is yours: we claim no rights over it.

The name, the logos and the artwork are **not** part of the license: a modified version needs its own name and look. See [MARCAS.md](../../MARCAS.md).

<sub>Safelayer Creatives© is the project's own brand, software by Bingzhan Studio®, made by the AUREA Studio team.</sub>
