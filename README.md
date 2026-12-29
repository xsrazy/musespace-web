<p align="center">
  <img src="docs/banner.png" alt="MuseSpace - All your Muse accounts. One app." width="860">
</p>

<h1 align="center">MuseSpace Web</h1>

<p align="center">
  <strong>All your Muse accounts. One app.</strong><br>
  The official website for MuseSpace, the Android app that keeps every<br>
  Muse account you use in one place.
</p>

<p align="center">
  <a href="https://musespace.tech"><img alt="Website" src="https://img.shields.io/badge/website-musespace.tech-006FFD?style=flat-square"></a>
  <a href="https://github.com/xsrazy/musespace-android/releases/latest"><img alt="App version" src="https://img.shields.io/github/v/release/xsrazy/musespace-android?style=flat-square&color=006FFD&label=app"></a>
  <img alt="Platform Android" src="https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-blue?style=flat-square"></a>
  <a href="https://github.com/xsrazy/musespace-web/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/xsrazy/musespace-web?style=flat-square&color=006FFD"></a>
</p>

<p align="center">
  <a href="#screenshots"><strong>Screenshots</strong></a> ·
  <a href="#about-musespace">About</a> ·
  <a href="#download">Download</a> ·
  <a href="#this-repository">This repository</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#ringkasan-bahasa-indonesia">Bahasa Indonesia</a>
</p>

<p align="center">
  <a href="https://musespace.tech"><strong>Visit the website</strong></a> ·
  <a href="https://musespace.tech/#download">Download the app</a> ·
  <a href="https://github.com/xsrazy/musespace-android">Android app repo</a> ·
  Support: <a href="mailto:email@musespace.tech">email@musespace.tech</a>
</p>

---

MuseSpace is an Android app for people who work with more than one Muse account. Add your accounts once, switch between them in one tap, track token balances and reset times, back up and restore sessions, and control auto approve per account. Every account keeps its own fully isolated session, so accounts never overwrite each other, and everything stays on your phone.

> [!NOTE]
> **MuseSpace v1.6.0** adds password-encrypted backup that can include sign-in sessions, edit account name and email, per-account auto approve (off by default), and a daily 07:00 background refresh.

## Screenshots

<table width="100%">
  <tr>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/desktop.png" alt="MuseSpace website on desktop" width="100%"></td>
    <td align="center" valign="top" width="50%"><img src="docs/screenshots/mobile.png" alt="MuseSpace website on mobile" width="100%"></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%"><strong>Desktop</strong></td>
    <td align="center" valign="top" width="50%"><strong>Mobile</strong></td>
  </tr>
</table>

MuseSpace 1.6.0 app screens, rendered from the app code with example account data:

<table width="100%">
  <tr>
    <td align="center" valign="top" width="33%"><img src="docs/screenshots/app/app-dashboard.png" alt="MuseSpace app dashboard" width="100%"></td>
    <td align="center" valign="top" width="34%"><img src="docs/screenshots/app/app-accounts.png" alt="MuseSpace app account list" width="100%"></td>
    <td align="center" valign="top" width="33%"><img src="docs/screenshots/app/app-backup.png" alt="MuseSpace app backup screen" width="100%"></td>
  </tr>
  <tr>
    <td align="center" valign="top" width="33%"><strong>Dashboard</strong><br>Tokens, status, reset schedule</td>
    <td align="center" valign="top" width="34%"><strong>Accounts</strong><br>Search, labels, pin, sleep</td>
    <td align="center" valign="top" width="33%"><strong>Backup</strong><br>Export, import, encrypted sessions</td>
  </tr>
</table>

## About MuseSpace

| | |
| --- | --- |
| 🔀 **Multi account** | Add your Muse accounts once and open the chat for any of them without signing out and back in. Pinned, active, sleeping, and signed-out accounts are grouped so you always know where things stand. |
| 📊 **Token tracking** | See each account's token balance, the combined total across all accounts, and when balances reset. Usage is measured from real balance snapshots. |
| 🔐 **Backup and restore** | Export your accounts to a backup file and import them on another device, optionally including sessions protected with a password and strong encryption. |
| ✅ **Auto approve** | Optionally approve routine permission cards per account. Off by default, sensitive actions stay locked until you enable them yourself, and every decision is logged. |
| 🕖 **Daily refresh** | Balances refresh every day at 07:00 device time, in the background, plus on sign-in and import. |
| 🔔 **Reset alerts and reply notifications** | Know when tokens reset and when an agent answers, without checking every account by hand. |

## Download

<p align="center">
  <a href="https://github.com/xsrazy/musespace-android/releases/download/v1.6.0/MuseSpace-v1.6.0.apk"><img alt="Download MuseSpace v1.6.0 APK" src="https://img.shields.io/badge/Download-MuseSpace_v1.6.0_APK-006FFD?style=for-the-badge&logo=android&logoColor=white"></a>
</p>

| | |
| --- | --- |
| **Current version** | 1.6.0 |
| **Package** | `tech.musespace.app` |
| **Requires** | Android 9 (API 28) or newer |
| **APK size** | 9,993,661 bytes |
| **SHA-256** | `defecebc00e6186a8323af9b3112f4308b611cd5c5434f04f3b6e738e403db41` |

Get MuseSpace from the [download section](https://musespace.tech/#download) on the website or the [v1.6.0 GitHub Release](https://github.com/xsrazy/musespace-android/releases/tag/v1.6.0). App details, features, and build instructions live in the [Android app repo](https://github.com/xsrazy/musespace-android).

## This repository

This repo contains the source of the MuseSpace website: a single static page with full metadata (Open Graph, Twitter card, JSON-LD, sitemap, web manifest), the original MuseSpace logo and favicon set, app screenshots, and the official Cartesia Startups logo in the footer. It is hosted on Vercel with clean URLs and security headers from [`vercel.json`](vercel.json).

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
├── assets/                 Logo, favicons, OG image, fonts, app screenshots
├── docs/                   Banner, social preview, screenshots
├── manifest.webmanifest    Web app manifest
├── robots.txt
├── sitemap.xml
└── vercel.json             Hosting headers
```

## FAQ

### Is MuseSpace an official Muse app?

> No. MuseSpace is an independent Android app for people who use multiple Muse accounts. It is not affiliated with Meta.

---

### How many accounts can I add?

> As many as you use. The dashboard totals tokens across all of them and each account keeps its own session and status.

---

### Are my sessions sent anywhere?

> Sessions stay in the app on your phone. The only export is a backup file you create yourself, and including sessions in it is optional and password encrypted.

---

### Why an APK instead of an app store?

> MuseSpace ships directly as an APK from this site and its GitHub releases.

---

### What does auto approve do?

> When you enable it for an account, trusted sites can skip routine approval cards. It is off by default and sensitive actions stay locked until you turn them on per account.

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first, and see [SECURITY.md](SECURITY.md) for reporting security issues.

## Support

Questions or feedback: [email@musespace.tech](mailto:email@musespace.tech)

If MuseSpace helps you, consider [sponsoring the project](https://paypal.me/xsrazydev).

## Ringkasan Bahasa Indonesia

MuseSpace adalah aplikasi Android untuk mengelola banyak akun Muse dalam satu aplikasi. Setiap akun punya sesi terpisah, saldo token dan waktu reset terpantau di dashboard, backup bisa membawa sesi dengan enkripsi password, dan auto approve per akun mati secara bawaan. Repo ini berisi situs resminya di musespace.tech. MuseSpace proyek independen, tidak berafiliasi dengan Meta.

## License

[MIT](LICENSE)

---

<p align="center">
  MuseSpace is an independent product and is not affiliated with Meta.<br>
  Supported by <a href="https://www.cartesia.ai/startups">Cartesia Startups</a> ·
  <a href="https://musespace.tech">musespace.tech</a>
</p>
