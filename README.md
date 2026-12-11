# 🌟 SiTa (`v1.7.0`) — Eye-Friendly Swiss Army Knife & Grandparent AI-Ready PWA

[![Live Main App](https://img.shields.io/badge/Live%20PWA-sita--dxk.pages.dev-10b981?style=for-the-badge)](https://sita-dxk.pages.dev/)
[![Grandparent Preview](https://img.shields.io/badge/Grandparent%20Mode-senior--care.sita--dxk.pages.dev-f59e0b?style=for-the-badge)](https://senior-care.sita-dxk.pages.dev/)
[![Showcase](https://img.shields.io/badge/Showcase-sita--dxk.pages.dev%2Flaunch-1d4ed8?style=for-the-badge)](https://sita-dxk.pages.dev/launch)
[![Version](https://img.shields.io/badge/Version-v1.7.0-6366f1?style=for-the-badge)](./CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-4b5563?style=for-the-badge)](./LICENSE)

**SiTa** is a zero-server, offline-first, WCAG AAA high-contrast Progressive Web App engineered for phones, tablets, desktops, and compact smartwatches (`≤ 340px`). It pairs a full daily task, medicine, and location assistant with a **1-Tap Grandparent AI-Ready Mode** (`sita_senior_mode_v1`) and a dedicated **`senior-care`** preview deployment.

---

## ✨ What's New in `v1.7.0`

* **👴👵 1-Tap Grandparent AI-Ready Mode (`sita_senior_mode_v1`):**
  * Toggle between the full Swiss Army Knife dashboard and an **XL `22px+` Senior Layout** (`64px` icon + label buttons) directly in the header—or visit the dedicated branch at **[senior-care.sita-dxk.pages.dev](https://senior-care.sita-dxk.pages.dev/)**.
  * Includes 3 oversized focus cards (**💊 My Medicines**, **📅 Today's Schedule**, **📞 Call Family / Help**), **🗣️ Ask SiTa** plain-language spoken helper (`0.85x` clear speech rate), **🔍 Read This For Me** magnifier & plain-English reader, **🛡️ Is This Safe?** anti-scam message checker, a 10-second **↩️ Undo Last Tap** safety bar, and **🔒 Lock Layout**.
* **📲 QR Code Cross-Device Sync (`📲 Sync` Modal):**
  * Generates a scannable QR code from your private `#import=...` schedule payload on desktop and scans via phone camera (`BarcodeDetector` / `jsQR`) for a 1-second handoff with zero cloud accounts.
* **💊 Camera Prescription / Doctor's Order Scanner (`💊 Scan Order`):**
  * Snaps or uploads a photo of a pill bottle or discharge instruction, extracts text via client-side OCR (`Tesseract.js`), parses schedules through **SiTa Lite AI**, and requires human confirmation before saving to `sita_tasks_v1` and `sita_dose_log_v1`.
* **🧰 5 Swiss Army Knife Blades:**
  1. **OS Share Target + Clipboard Intake (`📋 Paste Clipboard`):** Receives shared text/links from Android/desktop apps via `manifest.json` `share_target`.
  2. **Screen Wake Lock & OLED Bedside Dim (`🌑 Bedside Dim`):** Keeps the screen awake during medicine/focus routines or dims into a giant low-glare bedside clock.
  3. **Hands-Free Voice Command Mode (`🎧 Hands-Free`):** Continuous voice listening (`SpeechRecognition`) to add tasks, read schedules, or check time.
  4. **Emergency & Doctor ICE Card (`🆘 ICE Card`):** 1-tap `tel:` / `sms:` family & doctor contacts paired live with your active medicines (`sita_dose_log_v1`).
  5. **PWA App Icon Shortcuts & Live Task Badge:** Long-press app icon shortcuts in `manifest.json` + live remaining-task count badge (`navigator.setAppBadge()`).
* **🔌 Dormant Plug-In Bridge (`window.SiTaPlugins`):** Ready for private companion modules (`reginaldcoronado/sita-pro-lab` `v1.8.0`) without exposing any backend keys or endpoints.

---

## 🚀 Core Baseline Capabilities (`v1.0.0` – `v1.6.0`)

* **🔋 Toggleable Mobile/Tablet Battery Watchdog (`sita_battery_watch_v1`):** Spoken & banner alerts at **30%**, every **2% drop**, and an urgent **Web Audio chime + voice warning at 10%**.
* **🗺️ Floor/Room & Google Maps/Satellite Contact Navigator (`sita_nav_assist_v1` / `sita_contacts_v1`):** Spoken indoor room directions + 1-tap **🗺️ Map** and **🛰️ Satellite** links with `.vcf` vCard import.
* **🧠 SiTa Lite AI (`< 15 KB` Offline NLP):** Auto-extracts dates (*"today"*, *"tomorrow"*, *"next Friday"*), clock times, recurring intervals, and room locations.
* **📅 Infinite Calendar, ⏰ Pomodoro & Snooze Alarms, and 📝 Color-Coded Sticky Notes:** 100% local `localStorage` persistence with Save-Anywhere backup (`showSaveFilePicker()`) and offline Service Worker caching (`sita-pwa-cache-v1.7.0`).

---

## 🗂️ Repository Files

* `index.html` — Standalone single-file SiTa `v1.7.0` PWA (Main + 1-Tap Grandparent Mode)
* `manifest.json` — W3C Web App Manifest with `share_target` and 4 PWA home-screen shortcuts
* `sw.js` — Offline Service Worker (`sita-pwa-cache-v1.7.0`)
* `launch.html` & `_redirects` — Standalone showcase landing page (`/launch`) and edge routing
* `CHANGELOG.md`, `CONTRIBUTING.md`, `LICENSE` (MIT), and `.nojekyll`