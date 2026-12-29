<div align="center">

<img src="docs/banner.png" alt="MuseSpace - All your Muse accounts. One app." width="100%">

# MuseSpace Web

**All your Muse accounts. One app.**

The official website for [MuseSpace](https://musespace.tech), the Android app that keeps every Muse account you use in one place: switch accounts in one tap, track token balances and reset times, back up and restore sessions, and control auto approve per account.

[![Website](https://img.shields.io/badge/website-musespace.tech-006FFD?style=flat-square)](https://musespace.tech)
[![App version](https://img.shields.io/badge/app-v1.6.0-006FFD?style=flat-square)](https://musespace.tech/#download)
[![Platform](https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)](https://musespace.tech/#download)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Stars](https://img.shields.io/github/stars/xsrazy/musespace-web?style=flat-square&color=006FFD)](https://github.com/xsrazy/musespace-web/stargazers)

[**Visit the website**](https://musespace.tech) &middot; [**Download the app**](https://musespace.tech/#download) &middot; [**Android app repo**](https://github.com/xsrazy/musespace-android)

</div>

## Screenshots

| Desktop | Mobile |
| --- | --- |
| <img src="docs/screenshots/desktop.png" alt="MuseSpace website on desktop" width="100%"> | <img src="docs/screenshots/mobile.png" alt="MuseSpace website on mobile" width="100%"> |

MuseSpace 1.6.0 app screens rendered from the app code with example account data:

| Dashboard | Accounts | Backup |
| --- | --- | --- |
| <img src="docs/screenshots/app/app-dashboard.png" alt="MuseSpace app dashboard" width="100%"> | <img src="docs/screenshots/app/app-accounts.png" alt="MuseSpace app account list" width="100%"> | <img src="docs/screenshots/app/app-backup.png" alt="MuseSpace app backup screen" width="100%"> |

## About MuseSpace

MuseSpace is an Android app for people who run more than one Muse account. Every account stays signed in with its own separate session, so switching is instant and nothing gets mixed up.

- **Multi account** - Add your Muse accounts once and open the chat for any of them without signing out and back in. Pinned, active, sleeping, and signed-out accounts are grouped so you always know where things stand.
- **Token tracking** - See each account's token balance, the combined total across all accounts, and when balances reset. Usage is measured from real balance snapshots.
- **Backup and restore** - Export your accounts to a backup file and import them on another device, optionally including sessions protected with a password and strong encryption.
- **Auto approve** - Optionally approve routine permission cards per account. Off by default, sensitive actions stay locked until you enable them yourself, and every decision is logged.

## Download

Get MuseSpace 1.6.0 for Android from the [download section](https://musespace.tech/#download) on the website, or read more about the app in the [Android app repo](https://github.com/xsrazy/musespace-android).

## This repository

This repo contains the source of the MuseSpace website: a single static page with full metadata (Open Graph, Twitter card, JSON-LD, sitemap, web manifest), the original MuseSpace logo and favicon set, and the official Cartesia Startups logo in the footer.

### Run locally

No build step. Serve the folder with any static file server:

```bash
git clone https://github.com/xsrazy/musespace-web.git
cd musespace-web
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

### Project structure

```text
.
├── index.html              Landing page with full metadata
├── assets/                 Logo, favicons, OG image, Cartesia Startups logo
├── docs/                   Banner, social preview, screenshots
├── manifest.webmanifest    Web app manifest
├── robots.txt
├── sitemap.xml
└── vercel.json             Hosting headers
```

## Support

Questions or feedback: [email@musespace.tech](mailto:email@musespace.tech)

If MuseSpace helps you, consider [sponsoring the project](https://paypal.me/xsrazydev).

## License

[MIT](LICENSE)

---

MuseSpace is an independent product and is not affiliated with Meta. Supported by [Cartesia Startups](https://www.cartesia.ai/startups).
