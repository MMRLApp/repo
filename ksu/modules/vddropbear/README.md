![](/assets/88ee5bfb292f43b3.svg)

# VD Dropbear

  [![](/assets/7b8fdb7a9a64dd85.svg)](https://github.com/VD171/VD-dropbear/releases/latest)
  [![](/assets/2117d80ef9c1b439.svg)](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/LICENSE)
  [![](/assets/fd352aa94ea30943.svg)](https://github.com/VD171/VD-dropbear/releases)
  [![](/assets/480e6b114f0f30f5.svg)](https://github.com/VD171/VD-dropbear/stargazers)

  [Releases](https://github.com/VD171/VD-dropbear/releases) ·
  [Wiki](https://github.com/VD171/VD-dropbear/wiki) ·
  [User guide](https://github.com/VD171/VD-dropbear/wiki/USER-GUIDE) ·
  [Configuration](https://github.com/VD171/VD-dropbear/wiki/CONFIGURATION) ·
  [Architecture](https://github.com/VD171/VD-dropbear/wiki/ARCHITECTURE) ·
  [AI agents](https://github.com/VD171/VD-dropbear/wiki/AI-AGENTS) ·
  [Changelog](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/CHANGELOG.md) ·
  [XDA thread](https://xdaforums.com/t/VD-Dropbear.4808524/)

**Languages:** English · [العربية](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.ar.md) · [Čeština](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.cs.md) · [Deutsch](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.de.md) · [Español](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.es.md) · [فارسی](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.fa.md) · [Français](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.fr.md) · [हिन्दी](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.hi.md) · [Bahasa Indonesia](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.id.md) · [Italiano](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.it.md) · [日本語](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.ja.md) · [한국어](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.ko.md) · [Nederlands](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.nl.md) · [Polski](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.pl.md) · [Português](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.pt.md) · [Русский](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.ru.md) · [Svenska](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.sv.md) · [ไทย](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.th.md) · [Türkçe](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.tr.md) · [Українська](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.uk.md) · [Tiếng Việt](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.vi.md) · [中文](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/README.zh.md)

A **standalone, fully configurable [Dropbear](https://matt.ucc.asn.au/dropbear/) SSH server**
packaged as a KernelSU / APatch / Magisk module. It launches on its own and depends on no other module.

⚠️ **A login defaults to a full ROOT shell.** Treat this like the keys to
the device: prefer public keys over passwords, and keep the port off the public Internet.

## Screenshots

  ![](/assets/05fcc89947474694.png) ![](/assets/324e0d7939a66fca.png) ![](/assets/430512015f55ae5e.png) ![](/assets/5fddc0c964872732.png)

## Why

Android's built-in way to get a shell on your own phone is ADB (USB debugging), and turning it on is
invasive and self-exposing. `adb_enabled` and `development_settings_enabled` are world-readable
settings, any app, SDK or anti-fraud / RASP library can read them, the connection is logged, and
there is no supported way to hide that ADB is, or ever was, enabled. The exposure follows you even on
a stock, non-rooted phone: to get a shell, you have to announce it.

VD Dropbear is the private alternative. On a rooted device it gives you a real SSH server (root
shell, SFTP and rsync over the network) with no `adb_enabled` tell, no USB-debugging flag, a banner
that hides the version, and credentials you control. Your access stays yours, instead of a
globally-readable "I am being debugged" flag that anything on the device can read.

## Features

- **One daemon, always.** It starts at boot and from the manager's **Action** button, and you can
**start / stop / restart** it from the WebUI at any time, never more than one instance.

- **Everything is configurable** from the WebUI (or `/data/adb/vddropbear/config`):

- port, and bind to loopback / all / IPv4 / IPv6 / specific addresses

- **start before first unlock (BFU) or only after it (AFU)**, a single toggle

- public-key and/or password authentication, max auth tries

- login shell, `HOME`, extra environment

- idle timeout, keepalive, receive window

- local / remote port forwarding and gateway ports (all **off** by default)

- host-key type (ed25519 / ecdsa)

- **Hidden version banner.** The SSH protocol requires *a* banner, so it cannot be removed, but VD
Dropbear replaces it with one that names neither the server nor its version. The key exchange can still
tell that it is a Dropbear, so this hides the version, not the software.

- **Secrets stored sensibly** (see [Security model](#user-content-security-model)).

- **Bring your own credentials.** Add authorized keys and password accounts. A login runs as the
account you authenticate as: **root** by default, or a lower-privilege Android account (`shell`,
`system`) with a password. Key login works for root only. The WebUI asks for a password of at least 12 characters and never stores it in clear text.

- **File transfer and sync built in.** The bundle ships `sftp-server`, `scp` and `rsync`, so SFTP,
sshfs, GUI clients and backups all work over the same connection.

- **SSH over USB, no ADB.** Turn on USB tethering and bind the daemon to the USB address: the same session over the cable, faster and steadier than wifi for large transfers.

- **Every device and emulator.** `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`. The daemon is built for Android 7.0 and newer, the file-transfer tools for Android 9.

- **Localized, themeable WebUI.** The interface speaks 22 languages (right-to-left aware for Arabic
and Persian), with **System / Dark / Light** themes and an adjustable interface scale. Each choice
is remembered on the device, all under **Interface** in the **Settings** tab.

## AI agents

A standing SSH endpoint turns your phone into something an **autonomous AI agent can operate
directly**. Any agent that can drive a shell or an SSH connection (Claude Code, aider, an
LLM-in-the-loop script, your own automation) gets a real root session on the device, over the
network, with no USB tether and none of ADB's self-exposing debug flags. The agent sees a normal
Linux-like shell and can:

- read and edit files, flip settings, and manage modules, packages and services;

- triage logs, pull artifacts, and run diagnostics or forensics on demand;

- move and sync files both ways over `scp` / `sftp` / `rsync`, for backups, migrations or provisioning;

- drive a whole fleet of rooted devices from one place, each reachable by its own key.

Because the project is built to be **AI-friendly**, with a documented configuration file, an explicit
runtime [env contract](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/patches/README.md), predictable paths and plain-text status, an agent can
discover how to use it without guesswork.

**Root by default, so treat it like root.** A default login lands as root, and you can also log in
as a lower-privilege account (`shell`, `system`), see the warning below. When you hand access to an
agent, give it its own credential (not your personal key) and scope the binds to the networks you
trust (a VPN address, or loopback when the agent runs on the device itself, never the open internet). To limit its reach, point it at a
lower-privilege account like `shell`, which needs password login, otherwise keep password auth off.
Removing a key blocks new logins, and **Stop** in the WebUI also closes every open session.

## Install

Flash the module zip in the KernelSU, APatch or Magisk manager (or from the command line with
`ksud module install` / `apd module install`) and reboot, which is when the manager activates it. Then open its
**WebUI**, set the port and add your keys. Magisk has no WebUI of its own: open the page with an app that
hosts module WebUIs, such as KsuWebUIStandalone or WebUI X.

## Security model

### Where secrets live: BFU vs AFU

`/data/adb` is **device-encrypted (DE)** storage: it is decrypted *before* the user unlocks the phone
(Before First Unlock), so anything there is readable pre-unlock. `/data/misc_ce` is
**credential-encrypted (CE)**: Android keeps it encrypted until the user unlocks (After First Unlock).

- **AFU mode (default, `START_IN_BFU=0`):** the daemon waits for unlock and reads its host key,
`authorized_keys` and password hashes from CE storage. Maximum protection, SSH works only after the
device has been unlocked once since boot.

- **BFU mode (`START_IN_BFU=1`):** the daemon starts before unlock so you can SSH in early (for
example, to unlock the device remotely). Its secrets then live on DE storage and are readable before
unlock, a deliberate and documented trade-off. Enable it only if you need pre-unlock SSH.

Switching the mode in the WebUI moves the keys, passwords and host key to the other store, so nothing
readable stays behind. If you edit the config file by hand, move them yourself.

We deliberately do **not** add our own encryption on top of CE: it is already encrypted with the
user's credential, and layering another cipher would need a key that has to live somewhere (on DE it
would be exposed, deriving it from the user credential just re-implements CE). That would buy a false
sense of security, not real protection.

### Passwords

Password login is **off by default**, because a login defaults to root and keys are far safer. When you do
set a password, the WebUI asks for at least 12 characters and stores only a hash, never clear text.

## Build

The server binary is built from **upstream [mkj/dropbear](https://github.com/mkj/dropbear)** with
a small, auditable patch set (see [`patches/`](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/patches/)): a neutral/configurable identity string,
config-driven paths for `authorized_keys` and the password file, and a session home and login-shell
patch. The prebuilt binaries are committed with per-file `sha256` provenance, and CI
rebuilds them from source whenever they or their build inputs change to prove they are byte-for-byte reproducible. Upstream
bumps are rebuilt and committed by hand. See [`.github/workflows/`](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/.github/workflows/) and
[`CONTRIBUTING.md`](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/CONTRIBUTING.md).

## Incremental updates (VDLU)

VD Dropbear ships the **[VDLiveUpdate](https://github.com/VD171/VDLiveUpdate) (VDLU)** engine (vendored in `module/vdlu/`): the module updates itself by fetching only
the files that changed (content-addressed blobs + a signed `manifest.json`), instead of re-downloading the
whole `.zip`. **Hardened** profile: the ed25519 signature is mandatory and downgrades are blocked, the
full `.zip` stays valid as a fallback.

- **On by default:** it checks the signed feed, and installs what changed, at boot (in the background,
never stalling it) and when you open the WebUI. Both switches are in the **Updates** tab.

- **LIVE** (no reboot): files are replaced in place. A no-op when no feed is reachable.

- **State** in `/data/adb/vddropbear/vdlu/`, outside the module, so it survives a reflash.

- **WebUI:** an **Updates** panel with a progress toast and cancel, a network policy and a silent mode.

## Documentation

- **[Wiki](https://github.com/VD171/VD-dropbear/wiki)**: the full documentation, browsable online.

- **[User guide](https://github.com/VD171/VD-dropbear/wiki/USER-GUIDE)**: install, keys, passwords, connecting, file transfer, BFU/AFU.

- **[Configuration](https://github.com/VD171/VD-dropbear/wiki/CONFIGURATION)**: every setting, with defaults.

- **[Architecture](https://github.com/VD171/VD-dropbear/wiki/ARCHITECTURE)** and **[File structure](https://github.com/VD171/VD-dropbear/wiki/FILE-STRUCTURE)**: how the module and daemon work, and where everything lives.

- **[AI agents](https://github.com/VD171/VD-dropbear/wiki/AI-AGENTS)**: using an autonomous agent over SSH, safely.

- **[Building](https://github.com/VD171/VD-dropbear/wiki/BUILDING)**: the build, and the Android crypt()/cross-compile story.

- **[Contributing](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/CONTRIBUTING.md)** and **[Security](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/SECURITY.md)**.

- **[Changelog](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/CHANGELOG.md)** and **[Code of Conduct](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/CODE_OF_CONDUCT.md)**.

Every wiki page is also translated into each language in the switcher above, the same sources live under [`docs/`](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/docs/).

## See also

- **[COPG-VD](https://github.com/VD171/COPG-VD)**: global device fingerprint spoofing, whole-device with per-app scope and a WebUI.

- **[VDBackup](https://github.com/VD171/VD-Backup)**: full app and data backup and restore as root, driven entirely from a WebUI.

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

- **E-mail:** [vd.priv8@pm.me](mailto:vd.priv8@pm.me)

- **XDA-Developers:** @VD171 [https://xdaforums.com/m/vd171.4699873/](https://xdaforums.com/m/vd171.4699873/)

- **XDA thread:** [https://xdaforums.com/t/VD-Dropbear.4808524/](https://xdaforums.com/t/VD-Dropbear.4808524/)

- **GitHub:** @VD171 [https://github.com/VD171](https://github.com/VD171)

## License

VD Dropbear's own code is **Apache-2.0**, see [LICENSE](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/LICENSE). The module also bundles third-party
binaries: [Dropbear](https://matt.ucc.asn.au/dropbear/) (MIT-style), OpenSSH's `sftp-server` and
`scp` (BSD), and `rsync` (GPL-3.0), each under its own license, see
[THIRD-PARTY-NOTICES.md](https://github.com/VD171/VD-dropbear/blob/f72898bf25b1fa3e14a81d1109c4d44bb4aca454/THIRD-PARTY-NOTICES.md), including how we comply with the GPL for rsync. Our
Apache-2.0 code is unaffected (the GPL binary is merely aggregated, not linked).

## Trademarks

VD Dropbear is an independent, unofficial project, not affiliated with or endorsed by any third party.
"Android" is a trademark of Google LLC. "SSH" is a registered trademark of SSH Communications Security.
VD Dropbear runs entirely on your device.

## Tags

`SSH` `Dropbear` `KernelSU` `Magisk` `APatch` `root` `sshd` `remote-access` `openssh-alternative` `Android` `BFU` `VD-dropbear`

📣 **Join the channel for updates:** @Priv8_VD [https://t.me/Priv8_VD](https://t.me/Priv8_VD)
