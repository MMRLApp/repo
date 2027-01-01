# VD Google

  ![](/assets/9282de0691661771.png)

  [![](/assets/8a20cf9b0eed2690.svg)](https://github.com/VD171/VD-Google/releases/latest)
  [![](/assets/c8389cb4de9cf42f.svg)](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/LICENSE)
  [![](/assets/8d08b505801836ab.svg)](https://github.com/VD171/VD-Google/releases)
  [![](/assets/1f22b1196d609080.svg)](https://github.com/VD171/VD-Google/stargazers)

  **Your Google services, read on your device. Nothing you see ever leaves it.**

  VD Google shows what Google itself records on your phone about RCS, Wallet and Play Integrity, and explains each item, without sending anything anywhere.

  [Releases](https://github.com/VD171/VD-Google/releases) ·
  [Wiki](https://github.com/VD171/VD-Google/wiki) ·
  [User guide](https://github.com/VD171/VD-Google/wiki/USER-GUIDE) ·
  [Architecture](https://github.com/VD171/VD-Google/wiki/ARCHITECTURE) ·
  [Privacy](https://github.com/VD171/VD-Google/wiki/PRIVACY) ·
  [Bundled binaries](https://github.com/VD171/VD-Google/wiki/BINARIES) ·
  [File structure](https://github.com/VD171/VD-Google/wiki/FILE-STRUCTURE) ·
  [Changelog](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/CHANGELOG.md) ·
  [XDA thread](https://xdaforums.com/t/VD-Google.4803837/)

**Languages:** English · [العربية](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.ar.md) · [Čeština](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.cs.md) · [Deutsch](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.de.md) · [Español](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.es.md) · [فارسی](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.fa.md) · [Français](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.fr.md) · [हिन्दी](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.hi.md) · [Bahasa Indonesia](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.id.md) · [Italiano](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.it.md) · [日本語](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.ja.md) · [한국어](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.ko.md) · [Nederlands](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.nl.md) · [Polski](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.pl.md) · [Português](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.pt.md) · [Русский](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.ru.md) · [Svenska](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.sv.md) · [ไทย](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.th.md) · [Türkçe](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.tr.md) · [Українська](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.uk.md) · [Tiếng Việt](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.vi.md) · [中文](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/README.zh.md)

  ![](/assets/306810362128b7fa.png)
  ![](/assets/dc57f59a0cc3228f.png)
  ![](/assets/9450057b92a49320.png)
  ![](/assets/f7a64af47dbb0d34.png)
  ![](/assets/9f6953aee912c6fb.png)

## App or WebUI

Every release comes two ways, and both read the same things on your device:

- **App**: the `.apk`, a normal Android app.

- **WebUI**: the `.zip`, a module you flash in your root manager (KernelSU, APatch or Magisk) and open from there.

Either way, root is required.

## What it shows

### RCS

Whether RCS is available for your line, your RCS number, the RCS state, the configuration version, how many of your contacts support RCS, the carrier entitlement, presence (UCE), and the related timestamps (provisioning, sync, last message, token expiry, and more). It also shows whether Gemini in Google Messages is ready: Magic Compose (Gemini's writing help), the on-device AI engine (AICore, which runs Gemini Nano), and Gemini chat, which is delivered over RCS.

### Google Wallet and Google Pay

Which payment app is installed, Google Wallet or Google Pay (Google splits payments between the two by country), whether your device is attested and allowlisted for payments, whether it has NFC hardware, the payment service and tap-to-pay state, whether your screen lock is accepted, and whether a card has ever been added. It also shows the reason Google Pay saved if it blocked the device.

### DroidGuard

Whether Google Play recognizes this device as certified. This is the Play Protect certification shown in the Play Store. Attestations this device has cached for Play Integrity and DroidGuard. The time shown is when each one expires.

### Attestations (Play Integrity)

The apps that recently asked Google Play Integrity to vouch for your device, each with its icon, its name, the full time of its last request, and how many requests it made in the current window.

Every item carries a short, plain-language explanation of what it really means.

## Privacy: zero telemetry

The VD Google app declares **no permissions at all**, not even internet access, and nothing it reads ever leaves your device: no telemetry, no analytics. You can confirm this in the manifest and in the source. The WebUI module can fetch its own signed updates over the network and, on a device without `curl`, a signed copy of that download tool. Requests for those files are the only thing it ever sends out.

## Requirements

- Android 8.0 (API 26) or newer.

- Runs on arm, arm64, x86 and x86_64 devices: phones, tablets, emulators and ChromeOS.

- **Root is required.** The information above lives in protected, system-only areas of Android. VD Google reads it with superuser access and does nothing else with it. Without root, the app only shows a screen explaining why root is needed.

## Timestamps

All times are shown in your device's current timezone, and the timezone is always labelled.

## AI agents

VD Google writes a single JSON **export**: a structured, machine-readable snapshot of what Google records on your device about RCS and Google Wallet / Google Pay, with no personal data in it. An agent auditing a device reads that one file instead of scraping several Google apps and databases by hand. The App and the WebUI produce the exact same schema, and generating the export never touches the network. See [docs/AI-AGENTS.md](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/docs/AI-AGENTS.md).

## Build

Always release, never debug. The Android app builds from `VDGoogle/` with `./gradlew assembleRelease`, the WebUI module is packaged with `webui/package.sh`. The native binary `sqlite3` is compiled from the public-domain SQLite amalgamation with the Android NDK and recorded with its SHA-256. See [Contributing](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/CONTRIBUTING.md), [Bundled binaries](https://github.com/VD171/VD-Google/wiki/BINARIES) and the [wiki](https://github.com/VD171/VD-Google/wiki).

## Incremental updates (VDLU)

VD Google ships the **[VDLiveUpdate](https://github.com/VD171/VDLiveUpdate) (VDLU)** engine (vendored in `webui/vdlu/`): the WebUI module updates itself by fetching only the files that changed (content-addressed blobs plus a signed `manifest.json`), instead of re-downloading the whole `.zip`. The **hardened** profile makes the ed25519 signature mandatory and blocks downgrades, and the full `.zip` stays valid as a fallback. The app `.apk` is unaffected and keeps its zero-permission, on-device reads.

- **Live, no reflash**: an update applies in place when you open the WebUI or from the Updates tab, and `service.sh` also checks in the background at boot. With no feed reachable it does nothing.

- **State** lives in `/data/adb/vdgoogle/vdlu/`, outside the module, so it survives a reflash.

- **WebUI**: an **Updates** tab with a progress toast and cancel, auto-update is on by default and can be turned off there.

## Documentation

- **[Wiki](https://github.com/VD171/VD-Google/wiki)**: all the docs, browsable online.

- **[User guide](https://github.com/VD171/VD-Google/wiki/USER-GUIDE)**: what each screen reads and what every result means.

- **[Architecture](https://github.com/VD171/VD-Google/wiki/ARCHITECTURE)** and **[File structure](https://github.com/VD171/VD-Google/wiki/FILE-STRUCTURE)**: how it works and where everything lives.

- **[Privacy](https://github.com/VD171/VD-Google/wiki/PRIVACY)**: every read goes through root, no telemetry, nothing you see ever leaves the device.

- **[Bundled binaries](https://github.com/VD171/VD-Google/wiki/BINARIES)**: provenance and SHA-256 of every bundled binary, for full auditing.

- **[Contributing](https://github.com/VD171/VD-Google/wiki/CONTRIBUTING)** and **[Security](https://github.com/VD171/VD-Google/wiki/SECURITY)**.

- **[Changelog](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/CHANGELOG.md)** and **[Code of Conduct](https://github.com/VD171/VD-Google/wiki/CODE_OF_CONDUCT)**.

## See also

- **[COPG-VD](https://github.com/VD171/COPG-VD)**: global device fingerprint spoofing, whole-device with per-app scope and a WebUI.

- **[VDBackup](https://github.com/VD171/VD-Backup)**: full app and data backup and restore as root, driven entirely from a WebUI.

- **[VDdropbear](https://github.com/VD171/VD-dropbear)**: a standalone rooted SSH daemon (Dropbear).

- **[VDInstaller](https://github.com/VD171/VD-Installer)**: a frictionless root sideload installer for single, batch and split APKs, with a Play Protect verifier toggle and install-source spoofing.

- **[VDInfos](https://github.com/VD171/VD-Infos)**: a device method debugger that reads each item through every method that can read it and compares them side by side.

- **[VDLiveUpdate](https://github.com/VD171/VDLiveUpdate)**: a flashless, incremental self-update engine embedded into KernelSU, APatch and Magisk modules.

- **[VDModules](https://github.com/VD171/VD-Modules)**: the home and catalog of VD171's Android ecosystem.

- **[@VictorGabriel7Dev/build.prop](https://github.com/VictorGabriel7Dev/build.prop)**: a dataset of Pixel `build.prop` fingerprints (fork of [@T3SL4](https://github.com/0x11DFE)).

- **[@VictorGabriel7Dev/mtproto-store](https://github.com/VictorGabriel7Dev/mtproto-store)**: use Telegram as an object store from a tiny Go CLI.

## Contacts

- [https://vd171.ru](https://vd171.ru/)

- [https://vd.priv8.ru](https://vd.priv8.ru/)

- [https://vd171.github.io/VD-Modules/](https://vd171.github.io/VD-Modules/)

- **Telegram:** @VD_Priv8 [https://t.me/VD_Priv8](https://t.me/VD_Priv8)

- **Channel:** @Priv8_VD [https://t.me/Priv8_VD](https://t.me/Priv8_VD)

- **Discord:** @VD.Priv8 [https://discord.com/users/1296831918989639721](https://discord.com/users/1296831918989639721)

- **E-mail:** [[email&#160;protected]](/cdn-cgi/l/email-protection#5620327826243f206e16263b783b33)

- **XDA-Developers:** @VD171 [https://xdaforums.com/m/vd171.4699873/](https://xdaforums.com/m/vd171.4699873/)

- **XDA thread:** [https://xdaforums.com/t/VD-Google.4803837/](https://xdaforums.com/t/VD-Google.4803837/)

- **GitHub:** @VD171 [https://github.com/VD171](https://github.com/VD171)

## License

**GNU AGPL-3.0-or-later**. See [LICENSE](https://github.com/VD171/VD-Google/blob/d29f7fccd354d0a82e2f2b40e08c51aae5c43c9f/LICENSE). Copyleft, including the network clause: anyone who runs a modified version (even as a service) must offer its source. Chosen deliberately to keep forks open.

## Trademarks

VD Google is an independent, unofficial project. It is not affiliated with, endorsed by, or sponsored by Google LLC. "Google", "Google Wallet", "Google Pay", "Google Play", "Play Integrity", "Android" and related names and logos are trademarks of Google LLC. VD Google only reads what is already on your device and sends nothing anywhere.

## Tags

`android` `privacy` `security` `rcs` `google-wallet` `play-integrity` `attestation` `nfc` `tap-to-pay` `no-telemetry` `root` `kernelsu` `apatch` `magisk` `on-device` `kotlin` `jetpack-compose` `material3` `vdgoogle`

📣 **Join the channel for updates:** @Priv8_VD [https://t.me/Priv8_VD](https://t.me/Priv8_VD)
