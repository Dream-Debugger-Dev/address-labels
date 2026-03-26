# 📄 Address Label Generator

A lightweight, mobile-friendly web app that converts Excel spreadsheets into beautifully formatted Word document address labels — ready to print.

No servers. No sign-ups. No installations. Just open and use.

![PWA](https://img.shields.io/badge/PWA-Installable-4f46e5?style=for-the-badge&logo=googlechrome&logoColor=white)
![Offline](https://img.shields.io/badge/Works-Offline-38a169?style=for-the-badge&logo=wifi&logoColor=white)
![Mobile](https://img.shields.io/badge/Mobile-Friendly-e53e3e?style=for-the-badge&logo=android&logoColor=white)

---

## ✨ What It Does

Upload an Excel file like this:

| Name | Phone no. | Full Address | City | State | Pin code |
|------|-----------|--------------|------|-------|----------|
| John Doe | 9876543210 | 42, MG Road, Sector 5 | Mumbai | Maharashtra | 400001 |

And get a downloadable `.docx` Word document formatted like this:

```
To Address :-
John Doe
Ph: 9876543210
42, MG Road, Sector 5, Mumbai, Maharashtra - 400001
```

Name and phone number are **bold**, address is auto-assembled from your columns. Ready to print on labels or envelopes.

---

## 🚀 Quick Start

### Option 1: Use Online (Recommended)
Visit the hosted version and start using immediately:

> **🔗 [https://Dream-Debugger-Dev.github.io/address-labels/](https://Dream-Debugger-Dev.github.io/address-labels/)**

*(Replace with your actual GitHub Pages URL after deployment)*

### Option 2: Use Locally
1. Download or clone this repo
2. Open `index.html` in any browser
3. That's it — no build steps, no dependencies to install

---

## 📱 Install as Phone App

This is a Progressive Web App (PWA) — install it on your phone for an app-like experience.

**Android (Chrome):**
1. Open the link in Chrome
2. Tap ⋮ menu → **"Install app"** or **"Add to Home Screen"**

**iPhone (Safari):**
1. Open the link in Safari
2. Tap the **Share** button (□↑)
3. Tap **"Add to Home Screen"**

Once installed, it appears as a regular app with its own icon, works offline, and has no browser bar.

---

## 📋 Supported Excel Formats

The app auto-detects common column name variations:

| Field | Accepted Column Names |
|-------|----------------------|
| Name | `Name`, `name`, `NAME` |
| Phone | `Phone no.`, `Phone`, `Phone No`, `Mobile` |
| Address | `Full Address`, `Address`, `FULL ADDRESS` |
| City | `City`, `city`, `CITY` |
| State | `State`, `state`, `STATE` |
| Pin Code | `Pin code`, `Pincode`, `PIN`, `Pin Code` |

The app intelligently combines address fields — it won't duplicate city, state, or pincode if they're already part of the full address.

---

## 🛠 Tech Stack

| What | How |
|------|-----|
| Excel parsing | [SheetJS (xlsx)](https://sheetjs.com/) via CDN |
| Word generation | Raw Open XML + [JSZip](https://stuk.github.io/jszip/) — no heavy libraries |
| Offline support | Service Worker with cache-first strategy |
| Installable | PWA with Web App Manifest |
| UI | Vanilla HTML/CSS/JS — zero build tools |

Everything runs in the browser. Your data never leaves your device.

---

## 📁 Project Structure

```
├── index.html          # The entire app (HTML + CSS + JS in one file)
├── manifest.json       # PWA manifest for installability
├── sw.js               # Service worker for offline caching
├── icon-192.png        # App icon (192x192)
├── icon-512.png        # App icon (512x512)
├── generate-icons.html # Helper to generate the icon PNGs
└── README.md
```

---

## 🔒 Privacy

- **100% client-side** — no data is uploaded anywhere
- **No analytics, no tracking, no cookies**
- **Works offline** after first visit
- Your Excel files are processed entirely in your browser

---

## 📝 License

MIT — use it, modify it, share it freely.

---

<p align="center">
  Made with ☕ for anyone who's tired of formatting address labels by hand.
</p>
