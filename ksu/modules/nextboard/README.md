![](/assets/b0b8d462dfee9e12.png)

# NextBoard

  **Your Gboard, with everything it is missing.**

  An endless clipboard, PC keys, 58 fonts, every symbol, and a scanner that reads your own screen.

  Zygisk module, free and open source.

  [![](/assets/25721190a7f17529.svg)](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/releases/latest)
  [![](/assets/502c09898814a8ee.svg)](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/releases)
  ![](/assets/55ec9a2bfef05ca9.svg)
  ![](/assets/ecdbd31755b7f1dd.svg)
  ![](/assets/d01e37e029a0655b.svg)
  [![](/assets/a78e1d1b894023c1.svg)](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/LICENSE)

  [**Download**](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/releases/latest)  · 
  [**Install**](#user-content-install)  · 
  [**What is new**](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/changelog.md)  · 
  [**Report a problem**](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/issues/new/choose)  · 
  [**COPG and Ferret**](#user-content-also-by-me)

You like how Gboard types. But it forgets what you copied an hour ago, it has no Ctrl key, and the symbol you need is never there.

So you try another keyboard, and miss Gboard after a day. NextBoard keeps the Gboard you have, with your languages, your theme and its
updates from Google, and puts the missing pages right into it.

![](/assets/5883517e4b673f21.png)
Texts, pictures and new screenshots stay until you delete them. Search in all of them, pin the ones you need every day, edit one before
you paste it, or select ten and paste them together. Even a text as long as a book does not slow the keyboard down.

![](/assets/17aa8be0b8ace6f4.png)
Somebody sent you a QR code, and now you need a second phone to scan it? Not anymore. Tap Scan, choose what is on the screen or the app you
were in a moment ago, and the link is there to tap. It reads barcodes too, and text in apps that do not let you select it. The camera and your
pictures work as well.

![](/assets/83e703e51b54d01e.png)
Esc, Tab, Ctrl, Alt, Shift, Win, Home, End, PgUp, PgDn, arrows and F1 to F12. Tap Ctrl, go back to the letters, press C, and it is Ctrl+C. For
Termux, remote desktops, code editors and everything else that was made for a real keyboard.

In Termux, Select all on the Edit page takes the whole line you are typing. Delete it, or type or paste over it.

![](/assets/ba65e61317ff8593.png)
In Termux Gboard only gives you letters. With NextBoard you can have its word suggestions there, with or without correction. It is off until you
want it.

![](/assets/3e624751081c1d27.png)
𝓼𝓬𝓻𝓲𝓹𝓽, 𝖌𝖔𝖙𝖍𝖎𝖈, 𝕠𝕦𝕥𝕝𝕚𝕟𝕖 and more. Type your words, see them in every font above the keys and tap one. For names, bios, captions and
chats, and nobody has to install anything to see them. Persian and Arabic have fonts of their own.

![](/assets/f3de9e7b4d17aeb7.png)
Brackets and math first, because you need them most. Then arrows, Greek, currency, hearts and cute ones, down to the pictures of old Egypt.
Search by name, and the ones you use stay on top.

![](/assets/667d4a27d0c7a619.png)
Take any font file from your storage and the whole keyboard wears it. Your own emoji set works the same way.

## Gboard alone, and with NextBoard

Gboard
With NextBoard

What you copied yesterday
Gone after an hour, unless you pinned it
Still there

Several clips pasted in one go
No
Yes

Ctrl, Alt, Esc, Tab, F1 to F12
No
One tap away

QR codes and barcodes
No
From the camera, a picture or the screen

Word suggestions in Termux
No
Yes, if you like

Symbols
The common ones
All your phone can draw, with search

Emoji where an app refuses them
No
Yes

Your own font and emoji set
No
Yes

Languages, themes, typing, updates
Yes
Yes, it is the same Gboard

And a few things you find on the way:

![](/assets/5f2a6509303bd056.png)
Select, cut, undo and jump by word, with big buttons
![](/assets/bdb1b9f7bf6d21fb.png)
Find a symbol by its name
![](/assets/b4ebd8b03ae12b93.png)
Settings in your root app, in English and Persian

## Install

### Requirements

What
Which

Android
12 or newer, arm64

Root
KernelSU, APatch or Magisk

Zygisk
**Magisk:** built in, switch it on in its settings
**KernelSU and APatch:** the module [Zygisk Next](https://github.com/Dr-TSNG/ZygiskNext) or [ReZygisk](https://github.com/PerformanC/ReZygisk)

Keyboard
[Gboard](https://play.google.com/store/apps/details?id=com.google.android.inputmethod.latin). Scan also needs Google Play services

### Steps

- If Zygisk was off, switch it on and restart the phone once.

- Download `NextBoard-x.y.z.zip` from the [latest release](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/releases/latest). Leave it zipped.

- Open the modules page of your root app, choose to install from storage and pick the zip. The installer checks your phone and tells you if
something is missing.

- Restart the phone.

- Tap into any text field. The new keys button beside Gboard's microphone opens NextBoard.

### Settings

In KernelSU and APatch, tap NextBoard in the list of modules. In Magisk, open it with
[KsuWebUI](https://github.com/5ec1cff/KsuWebUIStandalone).

### If the keys button is missing

- Zygisk is on, and NextBoard is on in the list of modules.

- Gboard is the keyboard you are using right now.

- Gboard is not on the DenyList of Magisk or of your Zygisk module.

- Still nothing? Open a [new issue](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/issues/new/choose) with your phone, Android and Gboard version.

### Update and remove

Your root app tells you when a new version is out. Install it like the first one.

To remove NextBoard, remove the module and restart the phone. Gboard is then as it was. The clips you saved stay in its folder until you clear
Gboard's storage in Android's settings.

## Your data

You should not have to believe me, so here is the whole source, and GitHub builds the zip of every release from it
[where everyone can watch](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/actions/workflows/release.yml).

- No server, no account, no ads. NextBoard sends nothing anywhere, there is no internet code in it.

- What you copy is kept on your phone only, in Gboard's own folder. Other apps cannot open it, unless you gave them root.

- Passwords that an app marks as such are not kept, and password fields are left alone.

- Scan reads with the Google Play services on your phone.

- Gboard itself is still Google's app. What it learns and sends is up to you in its own settings.

Look for yourself: [the clipboard](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/java/dev/nextboard/Clips.java), [the scanner](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/java/dev/nextboard/Scan.java),
[typing in Termux](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/java/dev/nextboard/Terminal.java) and [the part that runs with root](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/module/service.sh).

## Questions

**Does it replace Gboard?** No. It is your own Gboard with more pages in it. Remove the module and Gboard is as before.

**Does it survive a Gboard update?** Yes, updates come from Google as always. If a new Gboard ever fails to start three times in a row,
NextBoard turns itself off, so you always have a keyboard.

**Where are the new pages?** Clipboard, Text editing and Scan text in Gboard's menu open them, and so do the button beside the microphone and
the heart under the emoji.

**A tapped clip is typed instead of pasted?** That works in apps that do not allow pasting. On the settings page you can choose Android's own
paste.

**Scan does not read my language.** Text on the screen comes out exact in every language. In pictures and through the camera it knows Latin
letters, like English, Spanish or German. Codes work with all of them.

**Can I build or change it myself?** Yes, [here is how](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/CONTRIBUTING.md).

**Something does not work.** Open a [new issue](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/issues/new/choose) and write your phone, Android and Gboard version.

You like it? A star helps others to find it.

## Also by me

[![](/assets/d5621531ec704df5.png)](https://github.com/AlirezaParsi/COPG)

**[COPG](https://github.com/AlirezaParsi/COPG)**

Your games see a flagship phone and open the high FPS and HD graphics they keep for it. For each app its own device, CPU and more.
[![](/assets/659f208b0563aa07.png)](https://github.com/AlirezaParsi/ferret-releases)

**[Ferret](https://github.com/AlirezaParsi/ferret-releases)**

999,999 coins in your games, gems, levels and speed too. Memory scanner and code injection, for players and for developers.

Copyright 2026 AlirezaParsi, under the [Apache License 2.0](https://github.com/AlirezaParsi/NextBoard/blob/0bec0b902e72a9bc6082e1f519196cc9fa562222/LICENSE). The name NextBoard and its logo are not part of the license.
NextBoard has no connection with Google. Gboard is a trademark of Google LLC.
