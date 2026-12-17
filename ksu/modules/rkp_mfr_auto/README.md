![](/assets/e08d3536c4a9a080.png)

# RKP Manufacturer Auto-Match

  [![](/assets/86a8318b82211a2c.svg)](https://github.com/Najip/RKP-Mfr-Auto-Match/releases)
  [![](/assets/6935a7f3db58a90a.svg)](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/b11aee8d3a6d46e91d48f4e8b9e082f3b002a56f/LICENSE)
  ![](/assets/7fa420c24aa87d73.svg)

[English](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/b11aee8d3a6d46e91d48f4e8b9e082f3b002a56f/README.md) | [简体中文](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/b11aee8d3a6d46e91d48f4e8b9e082f3b002a56f/README.zh-CN.md)

Simple KSU / APatch / Magisk module to auto-match manufacturer props with your active RKP keybox.

Instead of hardcoding `nubia` (or whatever OEM the public RKP kb is from), this reads `map[3]` straight from the keybox that your keystore module actually uses at boot, and applies it via `resetprop`, with Zygisk handling Pixel Camera / whitelisted app restore. It keeps working when you switch to a different public RKP keybox later.

  
    ![](/assets/55db73bf273287b0.png)
    ![](/assets/58955fa8e9f755c2.png)
  

## Quick start

- Have a Zygisk provider (ReZygisk, Zygisk Next, BreZygisk, NeoZygisk, Magisk Zygisk, ...) and a keystore module (the original [Oh My Keymint](https://github.com/qwq233/OhMyKeymint) is preferred; TrickyStore, TrickyStore OSS, TEESimulator and TEESimulator-RS are detected too).

- Flash the zip from Releases in KSU / APatch / Magisk. Updates install hot; reboot only when the module card asks for it.

- Open the module WebUI to see what was detected. If your keybox is not RKP, or your phone already matches, the module touches nothing.

Found a problem? In the WebUI open **Settings > Report Issue**. If a keystore engine does not work for you, please report that too.

## Docs

Page
What is in it

[Keystore modules](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/b11aee8d3a6d46e91d48f4e8b9e082f3b002a56f/docs/keystore.md)
Supported modules, keybox locations, how the active keybox is chosen

[How it works](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/b11aee8d3a6d46e91d48f4e8b9e082f3b002a56f/docs/how-it-works.md)
Props, Zygisk per-app restore, whitelist / blacklist mode, detector apps, Oh My Keymint attestation IDs

[Install](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/b11aee8d3a6d46e91d48f4e8b9e082f3b002a56f/docs/install.md)
Install, hot-install, update, uninstall, dry-run

[WebUI](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/b11aee8d3a6d46e91d48f4e8b9e082f3b002a56f/docs/webui.md)
Home, Apps and Settings tabs

[Notes](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/b11aee8d3a6d46e91d48f4e8b9e082f3b002a56f/docs/notes.md)
Pixel Camera, strict banking / UPI apps

[Troubleshooting](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/b11aee8d3a6d46e91d48f4e8b9e082f3b002a56f/docs/troubleshooting.md)
Every error code in the WebUI, what it means and what to do

[Your own rkpvb.ko](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/b11aee8d3a6d46e91d48f4e8b9e082f3b002a56f/docs/custom-lkm.md)
Build the boot-state kernel object for a non-GKI or custom kernel in your fork

[Roadmap](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/b11aee8d3a6d46e91d48f4e8b9e082f3b002a56f/docs/roadmap.md)
What is planned and why

## Recommended pair

[Najip/OhMyKeymint-webui-addon](https://github.com/Najip/OhMyKeymint-webui-addon): a separate KernelSU WebUI addon for the original [Oh My Keymint](https://github.com/qwq233/OhMyKeymint) by qwq233. It edits OMK's target list, trust values, device identity, filter and TEE / StrongBox keyboxes, and shows OMK's status on its first page and in the module manager.

Installing both the original Oh My Keymint and this addon next to RKP Manufacturer Auto-Match is **optional but recommended**; the three are made to work together, and each one points to the others (the OhMyKeymint-webui-addon README recommends this module too). The installer of this module only prints a short note about them (🟢 installed / 🟡 optional, with the link); it never asks, installs or changes anything for them.

The Home tab here has a **Recommended modules** card for it: 🔗 **Connected** when it is installed, 🟡 yellow with an **Install** button when it is not. The button downloads the latest full release from GitHub, or the newest pre-release while there is no full release yet, and never a canary build (that repository only, checked to be the addon) and installs it with your module manager, no browser needed. If it fails, nothing is changed.

### Better together (optional)

Each module works on its own. Installed together, they also:

- **Apply a new keybox right away.** A keybox you apply, restore or remove in the addon's Keybox tab is applied in RKP-Mfr-Auto-Match at once (its Hot Apply), so the manufacturer props follow the keybox without a reboot.

- **Check each other.** The addon's **Health** tab has a row for RKP-Mfr-Auto-Match: whether its manufacturer props match your keybox, whether it needs Zygisk, and an **Apply keybox in RKP** button if it has not caught up.

- **Share updates.** With the update check on, each WebUI shows the other module's update at the top of its first page, with a button that opens the other WebUI in the same manager (KernelSU and its forks, APatch, MMRL, WebUI X, KsuWebUI).

- **Show the link.** The recommended-module card says 🔗 **Connected** when the other one is installed, 🟡 with an **Install** button when it is not.

- **Share the boot state.** The addon's Keybox tab shows the keybox's RKP boot state and what Duck Detector and your picked apps read with the kernel patch loaded, with a button that opens the kernel patch card here. Its Targets tab, on **Boot state (RKP)**, edits the same per-app list as the **Boot state** switches under each app in this module's Apps tab.

## Roadmap

Easiest first. Details in [docs/roadmap.md](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/b11aee8d3a6d46e91d48f4e8b9e082f3b002a56f/docs/roadmap.md).

-  Auto-read `map[3]` manufacturer from the keybox

-  WebUI (Home / Apps / Settings, themes)

-  Zygisk per-app restore, Pixel Camera detection, editable whitelist

-  Debug log and a pre-filled bug report button (log tools for developers are hidden)

-  Hot-install and KernelSU / Next update support

-  In-WebUI updater with Release / Pre-release / Canary channels (rolling canary build from CI)

-  Oh My Keymint / TrickyStore / TrickyStore OSS / TEESimulator / TEESimulator-RS detection and keybox discovery

-  English + Simplified Chinese WebUI that follows the system language

-  Report issue button with prefilled fields

-  Props health check in WebUI

-  Attestation-only test mode

-  Read-only keybox / OMK audit helper

-  Zygisk Next (ZN) API mode

-  Keep up with detector changes

## Credits

- [dlagia](https://github.com/dlagia): original idea and RKP manufacturer fix script ([`archive/fix-rkp.sh`](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/b11aee8d3a6d46e91d48f4e8b9e082f3b002a56f/archive/fix-rkp.sh)). This module grew from it.

- [qwq233/OhMyKeymint](https://github.com/qwq233/OhMyKeymint): the original Oh My Keymint, the preferred keystore module.

- [ITxiao6666/OhMyKeymint](https://github.com/ITxiao6666/OhMyKeymint): a fork of it, the setup this was first tested against; still supported.

- [5ec1cff/TrickyStore](https://github.com/5ec1cff/TrickyStore), [beakthoven/TrickyStoreOSS](https://github.com/beakthoven/TrickyStoreOSS), [JingMatrix/TEESimulator](https://github.com/JingMatrix/TEESimulator), [Enginex0/TEESimulator-RS](https://github.com/Enginex0/TEESimulator-RS): supported keystore providers.
