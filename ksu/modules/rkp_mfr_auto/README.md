![](/assets/e08d3536c4a9a080.png)

# RKP Manufacturer Auto-Match

  [![](/assets/fac6453b727edc6d.svg)](https://github.com/Najip/RKP-Mfr-Auto-Match/releases/latest)
  [![](/assets/6935a7f3db58a90a.svg)](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/LICENSE)
  ![](/assets/7fa420c24aa87d73.svg)

  [![](/assets/7e909f8293110530.svg)](https://github.com/Najip/RKP-Mfr-Auto-Match/releases)

[English](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/README.md) | [简体中文](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/README.zh-CN.md)

KSU / APatch / Magisk module that matches the manufacturer apps see to your active RKP keybox, through its own kernel object first and Zygisk as fallback.

At boot it reads `map[3]` straight from the keybox that your keystore module actually uses, and gives that manufacturer to the apps that check it. The main way is the module's own **kernel object (LKM)**: it sets each app's `Build.MANUFACTURER` as the app starts and shows picked apps a green boot state, with CPU hardware breakpoints, so nothing in memory changes for a hook scan to find. **Zygisk is the fallback**: it covers phones where the object can't load, and the few jobs the kernel can't do. It keeps working when you switch to a different RKP keybox later.

  
    ![](/assets/e397297e135f093d.png)
    ![](/assets/16c476bd46810910.png)
  

## Before you install

- This module changes how your phone's system behaves. Use it on a device you own, and keep a backup and a way to recover it.

- It is free and comes without warranty. You use it at your own risk. See the license for what you may do with the code.

- Some apps do not allow rooted or modified phones. Following their terms is up to you.

- Found a bug? Read the guide first, then include your version, device, root manager and log.

**What it changes:** the manufacturer, and for the apps you pick the boot state, that apps are told. It reads your active keybox file to find the manufacturer recorded in it.

**Internet:** only for downloads from GitHub that you start: updates of this module (the check when the WebUI opens is off by default) and TeeKa, from the WebUI or when you switch to it in the installer. The **More Modules** page (Settings > Links) loads its list from [najip.app](https://najip.app/) when you open it and downloads a module only when you tap **Install** or **Update**. Your keybox is not sent anywhere.

## Quick start

- Have a keystore module ([TeeKa](https://github.com/Najip/TeeKa) is preferred; TrickyStore, TrickyStore OSS, TEESimulator and TEESimulator-RS are detected too). A GKI kernel (`android12-5.10` to `android17-6.18`) runs the kernel object as is; a Zygisk provider (ReZygisk, Zygisk Next, BreZygisk, NeoZygisk, Magisk Zygisk, ...) is the fallback and is not required when the object loads.

- Flash the zip from Releases in KSU / APatch / Magisk. Without Zygisk, the installer loads the kernel object and installs in LKM mode; if the object will not load there, it stops and tells you. Updates install hot; reboot only when the module card asks for it.

- Open the WebUI. With Zygisk installed, go to **Settings**, kernel patch card, tap **Hot load**, and once it works turn on **Load at every boot**. Home then shows **Mode: LKM**. If your keybox is not RKP, or your phone already matches, the module touches nothing.

Also listed in the official catalogues: [KernelSU Modules](https://modules.kernelsu.org/en/modules/rkp_mfr_auto/) and the [KernelSU Next module repository](https://github.com/KernelSU-Next/KernelSU-Next-Modules-Repo), which KernelSU Next Manager reads.

## LKM first, Zygisk as fallback

Job
Kernel object (main)
Zygisk (fallback)

`Build.MANUFACTURER` per app (detectors and Google's apps get the keybox's, the rest their own)
Yes, as each app starts (**Manufacturer via kernel**, on by default)
When the object is not loaded, or for values longer than the phone's own

Green boot state for Duck Detector and the apps you pick
Yes, kernel only
No

Pixel Camera fix, Android 17 property override for detectors
No
Yes

Phone-wide `ro.product.manufacturer`
Not changed in LKM mode (no Zygisk)
Set with `resetprop`, apps given their own back

Home's **Mode** row says which one is working and why; in LKM mode the Zygisk row reads *LKM used, Zygisk not required*. Everything is in Settings, card **Green boot state for picked apps (kernel)**:

- **One Hot load / Hot unload button**, no reboot. Module updates keep a loaded object loaded (the new one goes in only if it changed, and the old one stays if the new one fails), and **Hot Apply** also hands the new keybox state to the loaded object. **Load at every boot** has a boot guard, so a faulty object can't bootloop the phone. [RKP-08](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/docs/troubleshooting.md#rkp-08)

- **Boot state.** When your keybox's RKP certificate records a boot state other than green, Duck Detector and the apps you turn on (a **Boot state** switch under each app in the Apps tab) read `green`. The signed certificate itself never changes.

- **Other kernels.** A custom GKI kernel can pick its KMI by hand or **Make from the boot image** (greyed out while an object already works; tick **Make & load anyway** to use it, and the old object stays if the new one won't load). Non-GKI kernels can [build their own object](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/docs/custom-lkm.md) in a fork, or use Zygisk.

Found a problem? In the WebUI open **Settings > Report Issue**. If a keystore engine does not work for you, please report that too.

## Docs

Page
What is in it

[Keystore modules](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/docs/keystore.md)
Supported modules, keybox locations, how the active keybox is chosen

[How it works](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/docs/how-it-works.md)
The kernel object and LKM mode, Zygisk fallback, props, whitelist / blacklist mode, detector apps, the keystore engine's attestation IDs

[Install](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/docs/install.md)
Install, hot-install, LKM mode without Zygisk, update, uninstall, dry-run

[WebUI](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/docs/webui.md)
Home, Apps and Settings tabs

[Notes](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/docs/notes.md)
Pixel Camera, strict banking / UPI apps

[Troubleshooting](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/docs/troubleshooting.md)
Every error code in the WebUI, what it means and what to do

[Your own rkpvb.ko](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/docs/custom-lkm.md)
Build the boot-state kernel object for a non-GKI or custom kernel in your fork

[Roadmap](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/docs/roadmap.md)
What is planned and why

## Recommended pair

[TeeKa](https://github.com/Najip/TeeKa): a keystore engine with a built-in KernelSU WebUI. One module handles the target list, trust values, device identity, filter and TEE / StrongBox keyboxes, and shows its status on its first page and in the module manager — no separate WebUI addon needed.

Installing TeeKa next to RKP Manufacturer Auto-Match is **optional but recommended**; the two are made to work together, and each one points to the other. The installer of this module only prints a short note about it (🟢 installed / 🟡 optional, with the link); it never asks, installs or changes anything for it.

The Home tab here has a **Recommended modules** card for it: 🔗 **Connected** when it is installed, 🟡 yellow with an **Install** button when it is not. The button downloads the latest full release from GitHub, or the newest pre-release while there is no full release yet, and never a canary build (that repository only, checked to be TeeKa) and installs it with your module manager, no browser needed. If it fails, nothing is changed.

### Better together (optional)

Each module works on its own. Installed together, they also:

- **Apply a new keybox right away.** A keybox you apply, restore or remove in the addon's Keybox tab is applied in RKP-Mfr-Auto-Match at once (its Hot Apply), so the manufacturer props follow the keybox without a reboot.

- **Check each other.** The addon's **Health** tab has a row for RKP-Mfr-Auto-Match: whether its manufacturer props match your keybox, whether it needs Zygisk, and an **Apply keybox in RKP** button if it has not caught up.

- **Share updates.** With the update check on, each WebUI shows the other module's update at the top of its first page, with a button that opens the other WebUI in the same manager (KernelSU and its forks, APatch, MMRL, WebUI X, KsuWebUI).

- **Show the link.** The recommended-module card says 🔗 **Connected** when the other one is installed, 🟡 with an **Install** button when it is not.

- **Share the boot state.** The addon's Keybox tab shows the keybox's RKP boot state and what Duck Detector and your picked apps read with the kernel patch loaded, with a button that opens the kernel patch card here. Its Targets tab, on **Boot state (RKP)**, edits the same per-app list as the **Boot state** switches under each app in this module's Apps tab.

## Roadmap

Easiest first. Details in [docs/roadmap.md](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/docs/roadmap.md).

-  Auto-read `map[3]` manufacturer from the keybox

-  WebUI (Home / Apps / Settings, themes)

-  Zygisk per-app restore, Pixel Camera detection, editable whitelist

-  Debug log and a pre-filled bug report button (log tools for developers are hidden)

-  Hot-install and KernelSU / Next update support

-  In-WebUI updater with Release / Pre-release / Canary channels (rolling canary build from CI)

-  TeeKa / CustomMyKeymint / TrickyStore / TrickyStore OSS / TEESimulator / TEESimulator-RS detection and keybox discovery

-  English + Simplified Chinese WebUI that follows the system language

-  Report issue button with prefilled fields

-  Props health check in WebUI

-  Green boot state for picked apps through a kernel object (hardware breakpoints, hot load)

-  LKM mode: manufacturer via kernel, installs without Zygisk when the object loads

-  Attestation-only test mode

-  Read-only keybox / OMK audit helper

-  Zygisk Next (ZN) API mode

-  Keep up with detector changes

## Community

- News and releases: [Najip Akar Community](https://t.me/najipakar), the Telegram channel

- Questions and help: [Najip Akar Chats](https://t.me/najipakar_chat), the Telegram chat

- More modules: [github.com/Najip](https://github.com/Najip)

## Credits

- [dlagia](https://github.com/dlagia): original idea and RKP manufacturer fix script ([`archive/fix-rkp.sh`](https://github.com/Najip/RKP-Mfr-Auto-Match/blob/34f096be26725df78ea9ea5d3836556c1b550681/archive/fix-rkp.sh)). This module grew from it.

- [qwq233/OhMyKeymint](https://github.com/qwq233/OhMyKeymint): the original Oh My Keymint, which the recommended engine, TeeKa, is a fork of. RKP no longer pairs with the original itself.

- [ITxiao6666/CustomMyKeymint](https://github.com/ITxiao6666/CustomMyKeymint): a fork of it, the setup this was first tested against; still supported.

- [5ec1cff/TrickyStore](https://github.com/5ec1cff/TrickyStore), [beakthoven/TrickyStoreOSS](https://github.com/beakthoven/TrickyStoreOSS), [JingMatrix/TEESimulator](https://github.com/JingMatrix/TEESimulator), [Enginex0/TEESimulator-RS](https://github.com/Enginex0/TEESimulator-RS): supported keystore providers.
