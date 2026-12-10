# HyperCool - Heat & Battery Fix

  ![](/assets/caa5cf73722d2798.jpg)

  [![](/assets/fb61196f6389487e.svg)](https://github.com/yudharn/HyperCool/releases/latest)
  [![](/assets/852140354482c705.svg)](https://github.com/yudharn/HyperCool/releases)
  ![](/assets/0acfadace01eb2a7.svg)
  [![](/assets/f2d84266538a32b1.svg)](https://github.com/yudharn/HyperCool/stargazers)

  KernelSU / Magisk module for Qualcomm and MediaTek phones.

  Less heat while you game and charge, less drain while the screen is off.

  [HyperCool WebUI showcase](https://raw.githubusercontent.com/yudharn/HyperCool/7fcb2da21330c8160e1e26ae25d81bbd409fd5fc/docs/hypercool-showcase.gif)

HyperCool is built for battery life, not peak performance. Everything is set in the WebUI, one switch per feature, and applied at the next boot. Turning a feature off, Revert or uninstalling puts the original values back. Features your phone does not support are skipped, and only a few small keepers run in the background, only for the features you turn on.

## Install

- Download the zip from [Releases](https://github.com/yudharn/HyperCool/releases/latest).

- Flash it in KernelSU, KernelSU Next, APatch or Magisk, then reboot.

- Open the WebUI (Magisk: through MMRL or KsuWebUI), pick a Quick preset or your own switches, Save and reboot.

Updates show up in the root manager through `update.json`. Changes per version: [CHANGELOG.md](https://github.com/yudharn/HyperCool/blob/7fcb2da21330c8160e1e26ae25d81bbd409fd5fc/CHANGELOG.md).

## Features

**Heat and charging**

- Heat guard: lower big-core limit and refresh rate while the battery is hot; can also hold the busiest background apps, stop app optimizing on the charger and turn on Battery Saver with the screen off

- Bypass Charging when hot, at a level or while gaming (Qualcomm and MediaTek), with more charging switches including Google Pixel and wireless charging

- Cooler charging with a current limit, also on older Snapdragon thermal levels and phones without charger levels, and only from a battery temperature you pick

- Battery temperature warning that names the busiest app

- Game battery mode: Android Game Mode with your own FPS cap and render resolution

**CPU and GPU**

- Big / little core, GPU and memory bus caps (with lock), GPU power collapse

- Calmer CPU governor (WALT / schedutil), lighter touch boost, background apps on little cores, prime core parking (Qualcomm)

- CPU keeper puts the caps back when the ROM undoes them

**Screen off**

- Deep CPU sleep, UFS power saving

- Keep Wi-Fi on; Location / Bluetooth, mobile data / NFC and 5G off after a few minutes (back at screen-on)

- Sensors paused for apps during screen-off

- Hibernate background apps a few minutes after screen-off (protected, default and in-use apps skipped)

- Wake lock hunter and alarm hunter

- F2FS cleanup and app optimization once a week

**Apps**

- Keep important apps alive, restrict other user apps

- Block apps in the background (exact alarms too, if you want), disable apps, hibernate never-used apps

- No mobile data in the background for chosen apps (Android's own Background data switch; open apps and Wi-Fi are not affected); the same button is offered in Top battery use and Recent activity

**Standby drain**

- Cached app freezer, aggressive Doze, fewer alarms in Doze, GMS Doze, App Standby, Android's drain monitor, clean the not-optimized list

- Wi-Fi / Bluetooth scanning off, Fast Pair off, slower screen-off Bluetooth scans, limited background location

- Stop app preloading on Xiaomi HyperOS / MIUI (prestart, preload, precache, smart cache, dex and startup-class preload)

- Less stats, logging and telemetry; analytics, ad packages and Joyose off

- More IMS, radio, Bluetooth snoop, logkit and display driver log switches off with the debug props

**Battery Saver and screen**

- Stronger Battery Saver with auto level, night Battery Saver, staged low-battery mode, screen dimming

- Refresh rate cap, adaptive refresh rate, lower rate for chosen apps, Smart Pixels, animation scale, lower resolution

**Extras**

- Scheduler, I/O and kernel tuning, balanced system defaults, MiGT / Metis / perfmgr off

- RAM optimizer, multitasking profile, ZRAM size and compression

- Faster network connections (TCP / BBR, for speed rather than battery)

- Flexible jobs prefer to run while charging and on a battery that is not low (Android 14+)

- Auto app cache clean, fewer background jobs, compact background apps when RAM is low

**Home**

- Quick presets: Recommended, Max battery, Cool gaming, Custom

- Recent activity, keeper status, search

- Battery check, battery history, idle drain, top battery use (with Block in background and No mobile data in background), reset battery usage counters, wake sources, CPU use now, battery calibration

- WebUI in English, Indonesian, Simplified Chinese, Russian, French, Spanish, Polish, Turkish, Vietnamese and Arabic

- Bug report in one tap

## Screenshots

  
    
      ![](/assets/21f45b1a781334f1.jpg)

      **Home**
    
    
      ![](/assets/a69a6bfa0a83d2b1.jpg)

      **Quick presets**
    
    
      ![](/assets/8f1507efd57c16fd.jpg)

      **Charging**
    
    
      ![](/assets/2e6bd70d388bca90.jpg)

      **CPU and GPU**
    
  
  
    
      ![](/assets/9591a1c32bc80487.jpg)

      **Battery health**
    
    
      ![](/assets/0d919c35225c1d49.jpg)

      **Storage**
    
    
      ![](/assets/a1cf2240a0685c81.jpg)

      **App cache**
    
    
      ![](/assets/95b84f6554dc2e4b.jpg)

      **Apps**
    
  

## Requirements

- Android 11+

- KernelSU, KernelSU Next or APatch (Magisk: open the WebUI with MMRL or KsuWebUI)

- Qualcomm or MediaTek SoC, any ROM

## Files

- `/data/adb/hypercool/config.conf` settings

- `/data/adb/hypercool/status.conf` last boot result

- `/data/adb/hypercool/boot.log` boot log

- `sh /data/adb/hypercool/restore.sh --all` puts every system change back by hand

## Credits

- Frosty by Drsexo (GPL-3.0): GMS component list and log cleanup commands

- Power Saver Pro by @ShastikXD & @TempMeow (some code by @kveld9)

- Hyper Optimize by Tatsh: kernel and Xiaomi quiet-down lists

- Xtreme Battery Saver (DethByte64), Universal GMS Doze, sysconfig-patcher

- WebUI Mono theme: design inspired by Duck ToolBox by Eltavine (MIT)

- WebUI reference: Specter by @dpejoh1

## Support

Note

If HyperCool is useful to you, Donations help keep updates coming:

[![](/assets/67f1a175c0b61642.svg)](https://ko-fi.com/yudharn)

Other ways to support: [SociaBuzz](https://sociabuzz.com/yudharn) · [QRIS](https://t.me/ArchivesModules/1476)

[![](/assets/b382df118317fa37.svg)](https://t.me/ModuleArchives)

## Disclaimer

HyperCool changes kernel and system settings. Use it at your own risk; the author is not responsible
for bootloops, data loss or damage. Make a backup first, and turn features off one by one if something
misbehaves. Provided without any warranty (see the GPL).

## License

GPL-3.0-or-later. Copyright (C) 2026 Yudharn. See [LICENSE](https://github.com/yudharn/HyperCool/blob/7fcb2da21330c8160e1e26ae25d81bbd409fd5fc/LICENSE).
Modified versions must stay GPL-3.0, keep the source open and keep this copyright notice.
Google Sans font: SIL Open Font License (`webroot/GoogleSans-OFL.txt`).
