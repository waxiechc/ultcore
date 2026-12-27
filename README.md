<div align="center">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/icon-night.webp"><img src="assets/icon-day.webp" width="88" alt=""></picture>

# UltCore

Disk cleanup and system monitoring for Mac

[Website](https://ultcore.pages.dev/?lang=en) &nbsp;·&nbsp; [Download 0.13.0](https://github.com/waxiechc/ultcore/releases/latest/download/UltCore-0.13.0.dmg) &nbsp;·&nbsp; [Version history](https://ultcore.pages.dev/versions?lang=en)

<a href="https://ultcore.pages.dev/?lang=en"><img src="assets/cover-en.jpg" alt="UltCore"></a>

</div>

## Features

<table>
<tr>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: light)" srcset="assets/en/day-clean.webp"><img src="assets/en/night-clean.webp" alt="Cleanup"></picture>

**Cleanup**

App caches, logs, old installers, Xcode build files and iPhone backups. Every file is listed before cleaning, and any of them can be unchecked.

</td>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: light)" srcset="assets/en/day-space.webp"><img src="assets/en/night-space.webp" alt="Disk"></picture>

**Disk**

A map of folders by size, what grew over the week and the month, files over 100 MB, duplicates, similar photos, and offloading of files already stored in iCloud.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: light)" srcset="assets/en/day-apps.webp"><img src="assets/en/night-apps.webp" alt="Apps"></picture>

**Apps**

Uninstall apps together with their caches and settings, find leftovers, and check for new versions in the App Store, Homebrew and with developers.

</td>
<td width="50%" valign="top">

<picture><source media="(prefers-color-scheme: light)" srcset="assets/en/day-system.webp"><img src="assets/en/night-system.webp" alt="System"></picture>

**System**

CPU, memory, battery, network and disk, running processes, startup items, and the permissions granted to apps.

</td>
</tr>
</table>

Also in UltCore:

- **Ask your Mac.** Type a question in plain words, such as "why is my Mac slow", and get an answer with numbers. Works offline.
- **History.** Most deleted files go to the Trash first and can be put back. Package manager caches, local Time Machine snapshots and unusable simulators are erased right away; UltCore lists them separately before cleaning.
- **Keep awake.** The Mac stays on during a download or while a chosen app is open.
- **Keyboard lock.** Turns off typing for two minutes so you can wipe the keys.
- **Scheduled cleanup.** Off by default. Moves caches and logs to the Trash weekly or monthly, and can notify you about low space.
- **Your menu.** Reorder or hide sections. Drag and resize the cards in the menu bar panel, and choose the reading next to the icon.
- **Five languages.** English, Russian, Ukrainian, German and Spanish.

The screens here show sample data.

## Installation

You need a Mac with Apple silicon or an Intel processor running macOS 15 or later.

1. Download [UltCore-0.13.0.dmg](https://github.com/waxiechc/ultcore/releases/latest/download/UltCore-0.13.0.dmg) and open the disk image.
2. Drag UltCore to the Applications folder and open it from there.
3. If macOS blocks the app, go to System Settings → Privacy & Security and click Open Anyway. This is needed once: the build is not notarized by Apple.

## Your data

UltCore checks files on the Mac itself. Once a day it asks GitHub about its own new version; you can turn this off. The Updates section asks the App Store, developers and Homebrew for app versions only when you open it. See the [Privacy](https://ultcore.pages.dev/privacy?lang=en) page for details.

## Rights

© 2026 waxie. All rights reserved. The site's code, design, texts and images may not be copied or used in other projects without permission. See [LICENSE](LICENSE).
