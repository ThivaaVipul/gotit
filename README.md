<p align="center">
  <img src="docs/readme/banner.svg" alt="Gotit: copy on your phone, paste on your PC" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ThivaaVipul/gotit/releases/latest"><b>Download</b></a>
  &nbsp;|&nbsp; Android 10+ &nbsp;|&nbsp; Windows 10 and 11 &nbsp;|&nbsp; Free, no ads, no tracking
</p>

Gotit shares what you copy between an Android phone and a Windows PC on the same Wi-Fi. Copied text and images cross over by themselves; files go when you send them. The two devices talk directly to each other, encrypted, with no server and no account.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/share-dark.gif">
    <img src="docs/readme/share-light.gif" alt="Gotit on a PC and a phone: text copied on the phone appears on the PC, a link crosses back, a file is dropped and sent, and one switch pauses both" width="100%">
  </picture>
</p>

## Features

- **Text, links and images** cross both ways as you copy them
- **Phone screenshots** land on the PC's clipboard, ready to paste
- **Files and folders:** share to Gotit on the phone; on the PC, drop them on the window, use Explorer's Send to, or copy them and press Ctrl+F2
- **One switch for both,** in the app, the phone's quick settings and notification, and the PC's tray
- **Recent list:** the last 20 things that crossed, one tap from the clipboard
- **Sensitive copies** show as dots and are gone after a minute
- **Updates itself,** from this repo's releases, with every download checked first

## Install

Get both files from the [latest release](https://github.com/ThivaaVipul/gotit/releases/latest).

1. **PC:** run `gotit-<version>-setup.exe`. The installer isn't code-signed, so Windows warns the first time: choose **More info**, then **Run anyway**.
2. **Phone:** open `gotit-<version>.apk` (arm64) and allow the install.
3. **Pair:** with both on the same Wi-Fi, tap your PC on the phone, check that both show the same code, and accept on the PC. If the phone can't find the PC, scan the PC's QR code.
4. **Finish setup** on the phone. Android lets no background app see what you copy, so Gotit uses an accessibility service to notice it. If its switch is greyed out, choose **Allow restricted settings** in Gotit's App info first. For a copy it misses, there is **Send** in the notification.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/pair-dark.gif">
    <img src="docs/readme/pair-light.gif" alt="Pairing: the phone finds the PC, both show the same four digits, and Accept links them" width="100%">
  </picture>
</p>

## Privacy

- What you copy goes straight from one device to the other over your own network, through an encrypted link that only the paired phone and PC can open.
- There is no server, no account and no tracking. The only thing Gotit looks up online is its own updates, here on GitHub.
- Its logs never hold what you copied, and sensitive copies are never saved to disk.

## Build it yourself

One Flutter app for both devices, with small native parts in Kotlin and C++. You need Flutter 3.44 (stable), plus the Android SDK for the phone app or Visual Studio's C++ tools for the Windows one.

```bash
git clone https://github.com/ThivaaVipul/gotit.git
cd gotit/app
flutter pub get
flutter test
flutter run -d windows       # or a connected phone
```

```text
app/               the Flutter app, for Android and Windows
installer/         the Windows installer
scripts/release/   works out the next version
docs/              plan, architecture and the images above
```

**Status:** v0.11, for one phone paired with one PC. A round of polish comes next. The design is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and the progress in [docs/PLAN.md](docs/PLAN.md).

## Licence and credits

The code is under the [MIT licence](LICENSE). The typeface is [Inter](app/assets/fonts/OFL.txt), under the SIL Open Font License. The animations are the app's own screens, rendered from its code with made-up content.
