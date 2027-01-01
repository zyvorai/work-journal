<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Work Journal: a quiet log of your workday. Stays on your Mac, encrypted.">

<p align="center"><b>Answer &quot;what did I do today?&quot; without sending your day to anyone.</b></p>

[![Release](https://img.shields.io/github/v/release/zyvorai/work-journal?label=release&color=0071e3)](https://github.com/zyvorai/work-journal/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/work-journal/) &nbsp;·&nbsp; [Documentation](docs/README.md) &nbsp;·&nbsp; [Privacy](docs/PRIVACY.md)

</div>

Which app was in front, which files changed in the folders you choose, turned into a timeline, a summary, a timesheet or a standup note. Encrypted on your Mac, sandboxed, no network entitlement.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ux/native-dark-overview.png">
  <img src="docs/ux/native-light-overview.png" alt="The overview window with a day's apps, files and summary (invented sample data)." width="100%">
</picture>

*A real app window rendered with invented sample data, not a capture of anyone's journal.*

> **Mac App Store:** *Zyvor Work Journal* has been submitted to Apple and is awaiting review, so it is not available there yet. The store edition has its own [privacy policy](https://zyvorai.github.io/work-journal/privacy.html).

## Quickstart

1. Download the DMG from the [latest release](https://github.com/zyvorai/work-journal/releases/latest). Developer ID signed and notarized by Apple; the SHA-256 is in the release notes and the `.sha256` file.
2. Open the DMG and drag Work Journal to Applications. Install steps: [docs/INSTALL.md](docs/INSTALL.md).

You need macOS 27 or later on Apple silicon. You do not need a key to use the app.

## What you get

<table>
<tr>
<td width="50%" valign="top">

**App timeline**<br>
Which app is in front, and when, from the system's frontmost-app notifications. No window titles, no URLs, no screen recording.

</td>
<td width="50%" valign="top">

**File activity**<br>
File names and paths only, never contents, in folders you choose. Build output, `.git` and similar noise are ignored.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Time away**<br>
Sleep, lock, the screen saver and 5 idle minutes end a session.

</td>
<td width="50%" valign="top">

**The day at a glance**<br>
Sidebar of days, active time, apps and files tiles, a summary, time per app and a timeline.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**On-device summaries**<br>
A template summary is always there; **Summarize on-device** uses Apple's Foundation Models framework where your Mac has it. The window says which one you are reading.

</td>
<td width="50%" valign="top">

**Exports**<br>
Markdown (standup), timesheet CSV and files CSV, for this day or the last 7 days.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**Encrypted**<br>
One AES-256-GCM file per day; the key lives only in your Keychain.

</td>
</tr>
</table>

**Checkable privacy.** The app is sandboxed, with no network entitlement:

```
codesign -d --entitlements :- /Applications/WorkJournal.app
```

lists only `app-sandbox`, `files.user-selected.read-write` and `files.bookmarks.app-scope`. See [docs/PRIVACY.md](docs/PRIVACY.md).

## Coming in the next version

These are not released yet: they are not in the current download or in the Mac App Store submission that is awaiting review.

- **Weekly report.** Totals, day-by-day bars, apps, files and a comparison with the week before. Copy it or save it as Markdown.
- **Search.** Search app, file and folder names across all the days in your journal.
- **Pinned days.** Pin a day to keep it beyond the retention period, until you unpin it or delete all data.
- **Daily goal.** An optional goal for active time, with progress in the window and the menu bar.
- **Quick copy.** Copy a summary, Markdown, timesheet CSV, file names or paths. The menu bar lists today’s top apps and copies today’s summary or the last 7 days.
- **Fix: quitting.** Quitting the app ends the open session, so time while it is not running is not counted as work.

## How it works

```mermaid
flowchart LR
  A["frontmost-app<br/>notifications"] --> E
  F["FSEvents on folders<br/>you choose"] --> E
  S["sleep, lock, idle<br/>markers"] --> E["one AES-256-GCM<br/>file per day"]
  K["key in your Keychain"] -.-> E
  E --> J["sessions + timeline"]
  J --> X["summary, Markdown,<br/>timesheet CSV, files CSV"]
```

[Details](docs/HOW-IT-WORKS.md)

## Limits

It records which app is in front, not what you do inside it. File activity is limited to the folders you choose. This is an early release: beyond its automated self-tests, the interface click-through, the folder picker, launch at login, VoiceOver and a clean-Mac install have not been tested by us.

## Documentation

| Topic | Pages |
|---|---|
| Start | [Install](docs/INSTALL.md) · [How it works](docs/HOW-IT-WORKS.md) · [FAQ](docs/FAQ.md) |
| Data | [Privacy](docs/PRIVACY.md) · [Exports](docs/EXPORTS.md) |
| Project | [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Trial and licence](docs/LICENSING.md) |

**The Work Journal source code is private.** This repository holds the documentation, website and downloads.

Copyright © 2027 Zyvor AI Labs Private Limited · [zyvor.dev](https://zyvor.dev)

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

The app runs without a key; for a 30-day trial key write to sales@zyvor.dev. No data is lost when it ends.
