## Note for reviewers

**WiFi Config Tuner** (`wifi_config_tuner`) tunes Qualcomm Wi-Fi settings in `WCNSS_qcom_cfg.ini` using Balanced, Performance or Custom profiles, managed from a WebUI.

**What it does as root**
- Overlays a copy of the device's Wi-Fi config through `system/`, and patches that copy. If the config exists only under `/data`, it is edited in place after a backup is made.
- On boot, re-applies the saved profile.
- On modular drivers, turns Wi-Fi off, unbinds and rebinds the driver, then turns Wi-Fi back on. Built-in drivers need a reboot instead.
- Stores the saved profile, snapshots and a boot log in `/data/adb/wcs/`. This folder remains after the module is removed.

**Requirements**
- A Qualcomm Wi-Fi chipset.
- On KernelSU 3.0 or newer, a metamodule such as `meta-overlayfs`.

**Source and build**
- Fully open source (GPL-3.0): https://github.com/sms1sis/WiFi-Config-Tuner
- The release ZIP is built by the public GitHub Actions workflow from that source, with Rust binaries for `arm64-v8a` and `armeabi-v7a`.
- The backend and WebUI make no network requests of their own, and fonts are bundled.


**Install notes**
- A fresh install offers a volume-key profile choice and defaults to Stock if there's no input. Updates keep the saved profile.
