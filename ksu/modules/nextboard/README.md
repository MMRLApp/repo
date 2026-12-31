![](/assets/e3d433fda1271f2a.png)

  **Keep your Gboard. Get everything it is missing.**

  An endless clipboard, PC keys, a screen scanner, 58 fonts and every symbol.

  Free, open source, no ads.

  [![](/assets/d2aa303072d9c14f.svg)](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/releases/latest)
  [![](/assets/05b94f3bec456824.svg)](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/releases)
  [![](/assets/3a761be3167ff63b.svg)](#user-content-install)

  [**Install**](#user-content-install)  · 
  [**What is new**](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/changelog.md)  · 
  [**Telegram**](https://t.me/NextBoard_Module)  · 
  [**Chat**](https://t.me/+c_ekegYaHdM2OGM8)

  ![](/assets/b4107076a087f512.png)
  ![](/assets/22cb57708f975420.png)
  ![](/assets/d94fdd5cd2c18f7d.png)
  ![](/assets/bb19a447db0ff288.png)
  ![](/assets/ca597b353aedb2e8.png)
  ![](/assets/e7902229ef2d28b1.png)

![](/assets/2d58db7a7cde3efb.png)

It takes the colors of your Gboard theme, whichever you choose.

## What you get

- **Clipboard:** texts, pictures and screenshots stay until you delete them. Gboard drops them after an hour

- **Only the link, only the code:** every link, number and email in a clip has a button of its own

- **PC keys:** Ctrl, Alt, Esc, Tab, arrows, Home, End and F1 to F12, for Termux and remote desktops

- **Fix it:** Tidy repairs copied commands with broken lines. Fix and Cleaner correct your text with an AI and a free key of your own

- **Scan:** QR codes, barcodes and text, from your screen, the last app, a picture or the camera

- **Dates in your other language:** type 30 Dec 2026 and get ‏۹ دی ۱۴۰۵ with one tap, or the other way round

- **Sums while you type:** 12*8 shows 96 above the letters. There is a page with √, π and sin too

- **Short words:** name a clip addr, type addr in any app, tap it

- **Locked clips:** behind your fingerprint or PIN

- **Wrong keyboard language?** One tap types the word again in the right one

- **In Termux:** word suggestions, if you want them

- **Your own font and emoji** on the whole keyboard

- **Backup** of your clips and settings, with a password if you like

Typing, languages, themes and updates stay Google's. It is the same Gboard.

## Install

You need Android 12 or newer (arm64), [Gboard](https://play.google.com/store/apps/details?id=com.google.android.inputmethod.latin), and KernelSU, APatch or Magisk with Zygisk.

- **Zygisk on.** Magisk has it in its settings. KernelSU and APatch need the module [Zygisk Next](https://github.com/Dr-TSNG/ZygiskNext) or [ReZygisk](https://github.com/PerformanC/ReZygisk).

- **Get the zip** from the [latest release](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/releases/latest) and install it in your root app. Do not unpack it.

- **Restart** the phone.

Now tap into any text field. There is a new button beside the microphone: **tap it for the PC keys, hold it for everything else.**

**The button is not there**

- Is Zygisk on, and NextBoard on in the list of modules?

- Is Gboard the keyboard you are using right now?

- Gboard must not be on the DenyList of Magisk or of your Zygisk module.

- Still nothing? In the settings, behind the ⓘ on top, NextBoard writes a report. Look through it and add it to a [new issue](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/issues/new/choose).

**Settings, backup and a new phone**
In KernelSU and APatch, tap NextBoard in the list of modules. In Magisk, open it with [KsuWebUI](https://github.com/5ec1cff/KsuWebUIStandalone). The settings speak 12 languages.

Going to a new phone? Save a backup, copy the file into Download on the new one, and bring it back in the settings there. Anyone who gets a backup without a password can read it.

**Update and remove**
Your root app tells you when a new version is out. Install it like the first one.

To remove it, remove the module and restart. Gboard is then as it was. Your saved clips stay in its folder until you clear Gboard's storage in Android's settings.

## Your data stays yours

- No server, no account, no ads. What you copy stays on your phone, in Gboard's own folder

- Password fields are left alone, and passwords an app marks as such are not kept

- While the phone is locked, nobody can open your clips, Scan or Fix it

- **One thing can go out, and only if you set it up:** when you tap Fix or Cleaner, the text goes to the AI you chose, with your own key. Without a key they do nothing

- The whole source is here, and GitHub builds every release from it [in the open](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/actions/workflows/release.yml)

**The small print**

- Fix and Cleaner send the text in the field, or the part you selected. In an empty field, a game or a terminal it can be your last clip, and you see it before. Never from password fields or in private mode. In Termux a single word is not sent, because it could be a password. What the provider does with it is up to its terms.

- The key is locked with the key store of your phone. It is in no backup and in no report. The versions of your text are kept for one day.

- Locked clips are hidden behind your fingerprint or PIN, not encrypted. An app that you gave root can still read all clips.

- Scan reads with the Google Play services on your phone.

- Gboard itself is still Google's app. What it learns and sends is up to you in its own settings.

Look for yourself: [the clipboard](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/java/dev/nextboard/Clips.java), [the scanner](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/java/dev/nextboard/Scan.java), [typing in Termux](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/java/dev/nextboard/Terminal.java), [backups](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/java/dev/nextboard/Backup.java), [the only file that uses the internet](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/java/dev/nextboard/Ai.java), and what runs with root, for [Scan](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/module/service.sh) and for [the settings](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/module/settings.sh).

## Questions

**Does it survive a Gboard update?** Yes. If a new Gboard ever fails to start three times in a row, NextBoard turns itself off, so you always have a keyboard.

**A clip is typed instead of pasted?** That works in apps that do not allow pasting. You can choose Android's own paste in the settings.

**Scan does not read my language?** On the screen it reads every language. In pictures and through the camera it knows Latin letters. Codes always work.

**Something is wrong, or missing?** Tell me in the [chat](https://t.me/+c_ekegYaHdM2OGM8) or open an [issue](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/issues/new/choose). Want to build or change it yourself? [Here is how](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/CONTRIBUTING.md).

If you like it, a star helps others to find it.

## Also by me

[![](/assets/d5621531ec704df5.png)](https://github.com/AlirezaParsi/COPG)
[![](/assets/659f208b0563aa07.png)](https://github.com/AlirezaParsi/ferret-releases)

**[COPG](https://github.com/AlirezaParsi/COPG):** your games see a flagship phone and open the high FPS and HD graphics they keep for it.

**[Ferret](https://github.com/AlirezaParsi/ferret-releases):** 999,999 coins in your games, gems, levels and speed too. Memory scanner and code injection.

Copyright 2026 AlirezaParsi, [Apache License 2.0](https://github.com/AlirezaParsi/NextBoard/blob/857ee55e60fa6172e1a97f514ffecd7e8abfa742/LICENSE). The name NextBoard and its logo are not part of the license. No connection with Google. Gboard is a trademark of Google LLC.
