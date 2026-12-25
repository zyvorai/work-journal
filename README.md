<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/work-journal-banner-dark.png">
  <img src="docs/social/work-journal-banner-light.png" width="840" alt="Work Journal: a quiet log of your workday. Stays on your Mac, encrypted.">
</picture>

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

## Quickstart

1. Download the DMG from the [latest release](https://github.com/zyvorai/work-journal/releases/latest). Developer ID signed and notarized by Apple; the SHA-256 is in the release notes and the `.sha256` file.
2. Open the DMG and drag Work Journal to Applications. Install steps: [docs/INSTALL.md](docs/INSTALL.md).

You need macOS 27 or later on Apple silicon. You do not need a key to use the app.

## What you get

| Feature | What it does |
|---|---|
| **App timeline** | Which app is in front, and when, from the system's frontmost-app notifications. No window titles, no URLs, no screen recording. |
| **File activity** | File names and paths only, never contents, in folders you choose. Build output, `.git` and similar noise are ignored. |
| **Time away** | Sleep, lock, the screen saver and 5 idle minutes end a session. |
| **The day at a glance** | Sidebar of days, active time, apps and files tiles, a summary, time per app and a timeline. |
| **On-device summaries** | A template summary is always there; **Summarize on-device** uses Apple's Foundation Models framework where your Mac has it. The window says which one you are reading. |
| **Exports** | Markdown (standup), timesheet CSV and files CSV, for this day or the last 7 days. |
| **Encrypted** | One AES-256-GCM file per day; the key lives only in your Keychain. |

**Checkable privacy.** The app is sandboxed, with no network entitlement:

```
codesign -d --entitlements :- /Applications/WorkJournal.app
```

lists only `app-sandbox`, `files.user-selected.read-write` and `files.bookmarks.app-scope`. See [docs/PRIVACY.md](docs/PRIVACY.md).

## Limits

It records which app is in front, not what you do inside it. File activity is limited to the folders you choose. This is an early release: beyond its automated self-tests, the interface click-through, the folder picker, launch at login, VoiceOver and a clean-Mac install have not been tested by us.

## Trial and licence

- **30-day trial key: sales@zyvor.dev.** Without a key everything works and a status line says so. After a trial ends, nothing is disabled either.
- **Paid licences:** [zyvor.dev/buy](https://zyvor.dev/buy#work-journal). Price: INR 2,999 per Mac per year incl. 18% GST in India (about US$30 excl. tax outside India). Teams of 5 or more Macs: INR 2,549 per Mac per year (about US$26 excl. tax), minimum 5 Macs (INR 12,745, about US$129), by invoice. Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking; international cards work (charged in rupees). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: contact sales@zyvor.dev. Buy: [zyvor.dev/buy](https://zyvor.dev/buy#work-journal) (30-day trial first).
- Details: [docs/LICENSING.md](docs/LICENSING.md). Licensed under the [Zyvor Production Licence v2.0](LICENSE). Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed. See also [NOTICE](NOTICE).

## Documentation

| Topic | Pages |
|---|---|
| Start | [Install](docs/INSTALL.md) · [How it works](docs/HOW-IT-WORKS.md) · [FAQ](docs/FAQ.md) |
| Data | [Privacy](docs/PRIVACY.md) · [Exports](docs/EXPORTS.md) |
| Project | [Changelog](CHANGELOG.md) · [Security](SECURITY.md) · [Trial and licence](docs/LICENSING.md) |

**The Work Journal source code is private.** This repository holds the documentation, website and downloads.

Copyright © 2026 Zyvor AI Labs Private Limited · [zyvor.dev](https://zyvor.dev)

## License

**Free, with no order** ([Work Journal Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.
