# VD Backup

  ![](/assets/76fb192988a24bc5.png)

  [![](/assets/857404a192980853.svg)](https://github.com/VD171/VD-Backup/releases/latest)
  [![](/assets/c8389cb4de9cf42f.svg)](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/LICENSE)
  [![](/assets/a759a2ea5110c731.svg)](https://github.com/VD171/VD-Backup/releases)
  [![](/assets/5e5da0dc61b62e43.svg)](https://github.com/VD171/VD-Backup/stargazers)

  **Full app and data backup and restore as root, driven entirely from a WebUI.**

  KernelSU / APatch / Magisk module. No "grant su" prompt, no toggling `sucompat`.

  [Releases](https://github.com/VD171/VD-Backup/releases) ·
  [Wiki](https://github.com/VD171/VD-Backup/wiki) ·
  [User guide](https://github.com/VD171/VD-Backup/wiki/USER-GUIDE) ·
  [AI agents](https://github.com/VD171/VD-Backup/wiki/AI-AGENTS) ·
  [Architecture](https://github.com/VD171/VD-Backup/wiki/ARCHITECTURE) ·
  [Bundled binaries](https://github.com/VD171/VD-Backup/wiki/BINARIES) ·
  [Changelog](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/CHANGELOG.md) ·
  [XDA thread](https://xdaforums.com/t/VD-Backup.4807267/)

**Languages:** English · [العربية](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.ar.md) · [Čeština](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.cs.md) · [Deutsch](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.de.md) · [Español](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.es.md) · [فارسی](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.fa.md) · [Français](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.fr.md) · [हिन्दी](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.hi.md) · [Bahasa Indonesia](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.id.md) · [Italiano](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.it.md) · [日本語](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.ja.md) · [한국어](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.ko.md) · [Nederlands](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.nl.md) · [Polski](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.pl.md) · [Português](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.pt.md) · [Русский](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.ru.md) · [Svenska](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.sv.md) · [ไทย](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.th.md) · [Türkçe](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.tr.md) · [Українська](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.uk.md) · [Tiếng Việt](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.vi.md) · [中文](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/README.zh.md)

Home
Apps
Schedule

![](/assets/d0f4f1b262ee53ca.png)
![](/assets/b22f16c64e0b7172.png)
![](/assets/b824d9b37f45e358.png)

**Destinations**
**Settings**
**Activity log**

![](/assets/3e3b005805b342f9.png)
![](/assets/4aaaab37f660fff6.png)
![](/assets/f68e288a3a27d53a.png)

## Why

VDBackup is a root **WebUI module** that backs up and restores your apps and their
data **without a companion app for the core features**, because the module is
already root, there is nothing to "allow". It aims to cover everything the popular
backup apps do, in one place, with a clean WebUI.

It is meant as the open, root-native **successor to Swift Backup, Neo-Backup and
Android-DataBackup**: the union of what they do, under AGPLv3, and it can even
import existing Neo-Backup and Android-DataBackup backups so you can move over.

## Features

- **Apps:** APK (base + splits), app data (`/data/data`), device-protected data
(`/data/user_de`), external data (`Android/data`), OBB, media.

- **System/special data:** permissions, AppOps, and (opt-in) SSAID, where root allows.

- **Backup modes:** **Full** (portable `tar.zst`), **Snapshot** (incremental +
versioned, via `restic`), **Mirror** (1:1 sync, via `rclone`/`rsync`) and **Differential** (only what
changed since the last Full, as a standard incremental `tar`, compressed like a Full).

- **Faithful preservation:** SELinux contexts, uid/gid, modes, xattr and capabilities.

- **Compression:** none / lz4 / zstd / gzip (gzip = "compatibility mode", opens anywhere).

- **Encryption:** optional and portable (`age` + passphrase), never
tied to device hardware, so a backup restores on another device or opens on a PC.
An encrypted backup also seals its metadata (permissions, app label, the file list),
so the files alone give nothing away, while the WebUI still lists it instantly.

- **Destinations:** local storage, SD card or USB drive, SFTP, SMB, WebDAV, FTP, S3 and 70+
more (`rclone`), plus `restic` repos. Optional Google Drive via a tiny opt-in companion.

- **Telegram:** back up to a private Telegram channel as unlimited cloud storage over MTProto, restore and delete from the WebUI too.

- **Integrity:** data archives are verified against the manifest after each backup, a check for
corruption re-reads the backups you already have, and dry-run and restore-test let you check
without touching anything.

- **Selective & batch restore:** restore any subset of a backup's items, or multi-select
several backups and restore them all at once, delete backups and keep an activity/audit
log of every destructive action.

- **Special backups:** messages (SMS/MMS/RCS), contacts and call log, Wi-Fi and Bluetooth,
calendar, wallpaper, private DNS and (opt-in) the full system settings, with an optional
portable JSON export of messages, call log, contacts and calendar you can open on a PC.

- **System files (`/data/adb`):** back up the root environment itself (modules, their data
and configs) all of it or a subtree you pick from a file tree, with every file restored to
its original owner and SELinux context so root keeps working. Advanced, only what you choose.

- **KeyStore-backed secrets:** detects apps whose logins live behind an Android KeyStore key
(AndroidX EncryptedSharedPreferences, flutter_secure_storage, or any app that owns a key),
and carries its keys and its Android accounts in an encrypted backup or a Snapshot. A restore puts
them back with no reboot and tries each key, so you know whether you need to sign in again. An
advanced **KeyStore vault** can snapshot and restore the whole
device keystore on the **same software KeyMint backend** (TEESimulator, OhMyKeymint,
TrickyStore), with automatic known-good safeguards at boot.

- **Scheduling + automation:** recurring **backup or restore** jobs targeting one app, a
set, or all the apps you installed, for one or more Android users (a work profile included), with keep-N
pruning, plus opt-in auto-backup on install/update and an excluded-apps list.

- **Install source:** restored apps report the Play Store as their install source by
default (toggleable), an advanced opt-in also forges the initiating package and source.

- **System-app mounting:** mount an installed app, or restore a backed-up one, as a system
app without touching the real `/system` partition (systemless overlay sub-module,
NoMount-aware), with a suggestion and check to hide it with HMA-OSS and SUSFS.

- **Background:** backup/restore run detached and survive closing the WebUI, with
start/finish notifications.

- **Migrate in:** imports existing Neo-Backup and Android-DataBackup backups,
including password-encrypted ones.

## AI agents

VDBackup is built to be welcoming to AI assistants and agents, not just people.
The engine speaks JSON (every `helper.sh` verb returns a single JSON object), the
code, docs and file structure are laid out for machine reading, and AI-assisted
contributions are reviewed and accepted like any other. An agent can administer
**every** action of the module headlessly through the same API the WebUI uses. See
**[docs/AI-AGENTS.md](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/docs/AI-AGENTS.md)** for the full control surface, and
[CONTRIBUTING.md](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/CONTRIBUTING.md#ai-contributors-welcome) to contribute.

## Install

- Download the latest `VD-Backup-<version>-<edition>.zip` from [Releases](https://github.com/VD171/VD-Backup/releases) (Android 8.0 or newer, the editions are explained below).

- Flash it in the KernelSU / APatch / Magisk manager, usable immediately, no reboot needed.

- Open the module's **WebUI** to configure and run backups. That's it.

**Editions.** Six zips per release. `universal-full`: every architecture and
every binary embedded (incl. `rclone` for cloud providers, `restic` for
snapshots), fully offline, nothing ever downloaded, any device, largest.
`universal-lite`: every architecture without the two biggest binaries
(`rclone`, `restic`), the smallest that works on any device, still does local backups and a local Mirror with no
download, and the first time you use a cloud destination (`rclone`) or snapshot
mode (`restic`) it offers to download that small per-architecture addon once
(verified by SHA-256) and caches it, so those features work too. `<abi>-full`
(`arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`): a single architecture with every
binary embedded, much smaller than `universal-full`. Know your arch -> pick
`<abi>-full`, want one zip for any device and do not mind a one-time download for cloud or
snapshots -> `universal-lite`, want everything embedded with zero downloads
(offline / recovery) -> a full edition. See [Releases](https://github.com/VD171/VD-Backup/releases).

New here? The [User guide](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/docs/USER-GUIDE.md) walks you from install to restore.

## Security

VDBackup runs as root and handles your app data and, optionally, your credentials
and encryption passphrases, a backup can hold sensitive data, so protect it with a
passphrase and keep it somewhere you trust. Credentials are kept in root-only files on
Android's credential-encrypted storage, locked until the first unlock after a reboot.
Backup encryption is never tied to device hardware, so the passphrase is what guards an
encrypted backup. Report a vulnerability per
[SECURITY.md](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/SECURITY.md).

## Build

The module is shell + WebUI plus per-ABI static binaries (`tar`, `zstd`, `lz4`,
`rclone`, `rsync`, ssh, `restic`) built for `armeabi-v7a`, `arm64-v8a`, `x86`,
`x86_64`. See [CONTRIBUTING.md](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/CONTRIBUTING.md) and the CI workflows.

## Portability

Your backups are **not locked into this module**. Everything uses standard formats
(`tar`, `gzip`, `zstd`, `lz4`, `age`, `restic`) that open on Windows, macOS and
Linux with common tools or file managers. Every encrypted backup ships with a
**RECOVERY** note containing the exact commands to decrypt and extract on a PC.

## Incremental updates (VDLU)

VDBackup ships the **[VDLiveUpdate](https://github.com/VD171/VDLiveUpdate) (VDLU)** engine (vendored in `vdlu/`): the module updates itself by fetching only the
files that changed (content-addressed blobs + a signed `manifest.json`), instead of re-downloading the
whole `.zip`. **Hardened** profile: the ed25519 signature is mandatory and downgrades are blocked, the
full `.zip` stays valid as a fallback.

- **Live** (no reboot for almost everything): updates apply when the WebUI opens or in the background at boot
via `service.sh`, a no-op when no feed is reachable. The few files Android only reads at boot wait
for the next reboot, and the WebUI says so.

- **State** in `/data/adb/vdbackup/vdlu/`, outside the module, so it survives a reflash.

- **WebUI:** an **Updates** panel with a progress toast and cancel. Automatic updates are on by default, at boot and
when the WebUI opens, and can be switched off there.

## Documentation

- **[Wiki](https://github.com/VD171/VD-Backup/wiki)**: the docs, browsable online.

- **[User guide](https://github.com/VD171/VD-Backup/wiki/USER-GUIDE)**: end to end, from install to restore.

- **[AI agents](https://github.com/VD171/VD-Backup/wiki/AI-AGENTS)**: drive every action headlessly over the JSON API.

- **[Architecture](https://github.com/VD171/VD-Backup/wiki/ARCHITECTURE)** and **[File structure](https://github.com/VD171/VD-Backup/wiki/FILE-STRUCTURE)**: how it works.

- **[Bundled binaries](https://github.com/VD171/VD-Backup/wiki/BINARIES)**: provenance and SHA-256 of every prebuilt binary, for full auditing.

- **[Recovery](https://github.com/VD171/VD-Backup/wiki/RECOVERY)**: open and decrypt a backup on a PC, no module needed.

- **[Contributing](https://github.com/VD171/VD-Backup/wiki/CONTRIBUTING)** and **[Security](https://github.com/VD171/VD-Backup/wiki/SECURITY)**.

- **[Changelog](https://github.com/VD171/VD-Backup/wiki/CHANGELOG)** and **[Code of Conduct](https://github.com/VD171/VD-Backup/wiki/CODE_OF_CONDUCT)**.

## See also

- **[COPG-VD](https://github.com/VD171/COPG-VD)**: global device fingerprint spoofing, whole-device with per-app scope and a WebUI.

- **[VDdropbear](https://github.com/VD171/VD-dropbear)**: a standalone rooted SSH daemon (Dropbear).

- **[VDGoogle](https://github.com/VD171/VD-Google)**: your Google services (RCS, Wallet, Play Integrity attestations), read on your device via root.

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

- **E-mail:** [[email&#160;protected]](/cdn-cgi/l/email-protection#0573612b75776c733d4575682b6860)

- **XDA-Developers:** @VD171 [https://xdaforums.com/m/vd171.4699873/](https://xdaforums.com/m/vd171.4699873/)

- **XDA thread:** [https://xdaforums.com/t/VD-Backup.4807267/](https://xdaforums.com/t/VD-Backup.4807267/)

- **GitHub:** @VD171 [https://github.com/VD171](https://github.com/VD171)

## License

[GNU AGPL-3.0-or-later](https://github.com/VD171/VD-Backup/blob/119daa56d6c8bc2684c8ddfe8f53be1bf73695de/LICENSE). Network copyleft: if you run a modified version,
even as a service, you must offer its source.

## Trademarks

VDBackup is an independent, unofficial project. It is not affiliated with, endorsed by, or sponsored by Google LLC or any other vendor. "Google Drive", "Android" and related names and logos are trademarks of their respective owners. VDBackup runs on your device and uploads only to the destinations you configure.

## Tags

`android` `backup` `restore` `app-data` `migration` `neo-backup` `databackup` `kernelsu` `apatch` `magisk` `webui` `root` `tar` `zstd` `restic` `rclone` `age` `encryption` `ssaid` `appops` `on-device` `agpl` `ai-friendly` `telegram` `rcs` `vdbackup`

📣 **Join the channel for updates:** @Priv8_VD [https://t.me/Priv8_VD](https://t.me/Priv8_VD)
