# 🌟 SiTa (`v1.6.0`) — Eye-Friendly Mobile & Tablet PWA Assistant

[![Live App](https://img.shields.io/badge/Live%20PWA-sita--dxk.pages.dev-1d4ed8?style=for-the-badge)](https://sita-dxk.pages.dev/)
[![Showcase](https://img.shields.io/badge/Showcase-sita--dxk.pages.dev%2Flaunch-15803d?style=for-the-badge)](https://sita-dxk.pages.dev/launch)
[![Version](https://img.shields.io/badge/Version-v1.6.0-b45309?style=for-the-badge)](./CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-4b5563?style=for-the-badge)](./LICENSE)

**SiTa** (*Simple To-Do Assistant*) is a zero-server, eye-friendly (WCAG AAA high-contrast Light/Dark + `A` / `A+` / `A++` font scaling) Progressive Web App designed for phones, tablets, desktops, and compact smartwatches (`≤ 340px`).

---

## ✨ What's New in `v1.6.0`
* **🔋 Smart Mobile/Tablet Battery Watchdog (`🔋 Battery On/Off` | `sita_battery_watch_v1`):**
  * Uses the Battery Status API (`navigator.getBattery()`) to watch unplugged tablet and phone battery levels.
  * Triggers spoken + banner recharge reminders starting at **30%**, repeating every **2% drop** (`30%`, `28%`, `26%`, ..., `12%`), and sounding a **Web Audio chime + urgent spoken alert at 10%** (and every 2% below 10% until plugged in).
  * Includes desktop test triggers (`🧪 Test 30% Notice` & `🔔 Test 10% Chime Alert`) inside the Battery Watchdog drawer.
* **🗺️ Floor, Room & Address Contact Navigator (`🗺️ Nav On/Off` | `sita_nav_assist_v1`):**
  * Attach an indoor **Floor / Room** (e.g., *"3rd Floor, Room 304"*) or **Street Address** to tasks, calendar events, and alarms—or let **SiTa Lite AI** extract rooms automatically from phrases like *"Meeting Room 304 tomorrow at 2pm"*.
  * Built-in **📇 Saved Address Contacts & Places** (`sita_contacts_v1`) with manual place entry and `.vcf` vCard contact file import.
  * When an alarm rings, SiTa speaks the room or destination aloud and displays 1-tap **🗺️ Map** and **🛰️ Satellite** launch buttons (`google.com/maps`) for outside addresses.

---

## 🚀 Core Features
* **🧠 SiTa Lite AI (`< 15 KB`, Offline Heuristic NLP):** Automatically detects dates (*"today"*, *"tomorrow"*, *"next Friday"*, *"in 3 days"*), times, recurring schedules (*"every day/week/month"*), and floor/room locations.
* **🎤 Voice Input & Spoken Read-Aloud (`🔊 Voice On/Off`):** Dictate tasks and sticky notes hands-free via Web Speech API and hear spoken alarm announcements via `speechSynthesis`.
* **💊 Medicine & Daily Routine Quick-Fill + Dose Log (`sita_dose_log_v1`):** 1-tap Morning/Evening medicine scheduling with streak tracking and printable timestamped dose history.
* **📅 Infinite Calendar (`sita_tasks_v1` / `sita_alarms_v1`):** Jump to any month or year (`1–99999`), view recurring task/alarm dots, and schedule directly on any day.
* **⏰ Live Clock, Pomodoro Focus Timer (`sita_pomo_stats_v1`) & Snooze Alarms:** `25m` Focus / `5m` Short Break / `15m` Long Break sessions with daily completion badges, Web Audio chimes, and 5-minute alarm snooze.
* **📝 Color-Coded Sticky Notes Wall (`sita_notes_v1`):** Sunny Yellow, Mint Green, Sky Blue, and Rose Pink notes with optional calendar/alarm pinning and Read-Aloud playback.
* **📲 Zero-Server Cross-Device Sync (`#import=...`):** Compresses tasks, alarms, sticky notes, dose history, and saved places into a private URL hash—no cloud account or database required.
* **💾 Save-Anywhere Backup & Offline PWA (`sw.js`):** Native File System Access (`window.showSaveFilePicker()`) with `.json` download fallback and offline Service Worker caching (`sita-pwa-cache-v1.6.0`).

---

## 🗂️ Repository Files
* `index.html` — Standalone single-file SiTa `v1.6.0` web application
* `sw.js` — Offline Service Worker (`sita-pwa-cache-v1.6.0`)
* `manifest.json` — W3C Web App Manifest for Android Chrome & iOS Safari home-screen installation
* `launch.html` & `_redirects` — Standalone showcase landing page (`/launch`) and edge redirects
* `CHANGELOG.md` & `LICENSE` — Version history and MIT License