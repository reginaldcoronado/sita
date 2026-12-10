\# Changelog



All notable changes to \*\*SiTa (Smart Integrated Task \& Triage Assistant)\*\* are documented in this file.

Versioning follows \[Semantic Versioning](https://semver.org/) (`v1.0.0` marks the standalone spin-out from \*\*Simple To-Do Assistant v13\*\*).

## [v1.6.0] — 2026-12-10 (Smart Battery Guardian & Maps / Satellite / Room Navigator)

### Added
* **Toggleable Smart Battery Guardian (`🔋 Guard On/Off`):** Monitors tablet/phone battery (`navigator.getBattery()`), alerts at **30%**, repeats every **2% drop** (`28%`, `26%`, `24%`...), and triggers a **Web Audio chime + spoken warning at 10% or lower** (plus a built-in threshold test drawer).
* **Toggleable Maps, Satellite & Indoor Room/Floor Navigator (`🗺️ Nav On/Off`):** Lets users attach **🚪 Next Room / Floor** instructions or **📍 Street Address / Contact** destinations to tasks, calendar events, and alarms—complete with a **📇 Address Contacts** directory and 1-tap **🗺️ Maps** + **🛰️ Satellite** links.

## [v1.5.0] — 2026-12-10 (Zero-Server Cross-Device Link Sync & Print Sheet)

### Added
* **Zero-Server Cross-Device Sync (`📲 Sync Devices`):** Generates a self-contained, Unicode-safe URL hash (`#import=...`) carrying tasks, recurring medicine alarms, sticky notes, and dose logs across devices without cloud servers or accounts.
* **Incoming Sync Merge / Replace Prompt & Privacy Hash Scrub:** Automatically detects incoming `#import=` links, prompts to Merge or Replace, and cleans the URL bar via `history.replaceState`.
* **One-Tap Print Button (`🖨️ Print`)** on **✅ Today** for clean `@media print` schedule and dose sheets.

## [v1.4.0] — 2026-12-10 (SiTa Lite AI Smart Parser & Pomodoro Focus Timer)

### Added
* **SiTa Lite AI Natural-Language Parser (`parseNaturalTask`):** Automatically extracts relative dates (*"today"*, *"tomorrow"*, *"next Friday"*, *"in 3 days"*), clock times (*"at 2pm"*, *"8:30 am"*), and recurrence (*"every day"*, *"weekly"*, *"monthly"*) from typed or spoken tasks.
* **Pomodoro Focus & Break Timer (`sita_pomo_stats_v1`):** Added a high-contrast `25m Focus` / `5m Break` / `15m Long Break` countdown card inside **⏰ Clock** with live progress bar, top-pill countdown indicator, chime + voice alerts, and daily session counter.

## [v1.3.0] — 2026-12-10 (Voice Input, Spoken Reminder Alarms & Medicine Dose History Log)

### Added
* Tap-to-Speak voice dictation (`🎤 Speak`) on the **Today** task input and **Sticky Notepad** (`SpeechRecognition` with graceful fallback).
* Spoken reminder voice (`🔊 Voice On/Off` + `🔊 Read`) using `window.speechSynthesis` so alarms and sticky notes can be read aloud hands-free.
* **Medicine & Routine Dose History Log** (`sita_dose_log_v1`) with `🔥 Streak` badges, automatic check-off timestamps, and a 1-click **🖨️ Print Log** stylesheet.

## [v1.2.0] — 2026-12-10 (Recurring Tasks & Daily Medicine Alarms)

### Added
* Grade-1 repeat picker (`🔁 Once`, `🔁 Every Day`, `🔁 Every Week`, `🔁 Every Month`) across **Today**, **Infinite Calendar**, and **Clock** alarms, plus one-tap **💊 Morning Meds (8 AM)** and **💊 Evening Meds (8 PM)** presets.
* Automatic next-occurrence rollover when checking off a recurring task, paired with infinite future-date projections on the Calendar and daily repeating alarm chimes.

## [v1.1.1] — 2026-12-10 (Dedicated `❓ How-To` Quick Instructions Modal)

### Added
* Dedicated **`❓ How-To`** button in the top eye-comfort header opening a large-print, 3-part quick guide (**How to Access & Install**, **How to Work Each Tab**, and **How to Download Your Data or Offline App**) while keeping the primary workspace clutter-free.

## [v1.1.0] — 2026-12-10 (Eye-Friendly Grade-1 UI, Infinite Calendar, Alarm Clock & Sticky Notepad)

### Added
* Eye-friendly WCAG AAA warm-paper Light mode, low-halations Dark mode, and 3-step text magnifier (`A` / `A+` / `A++`) for glasses wearers.
* Grade-1 4-tab layout (`Today`, `Calendar`, `Clock`, `Notes`) responsive from smartwatch (`<=340px`) to phone and laptop.
* Infinite Calendar (`Prev`/`Next` forever + Jump to Year) linked to tasks, schedule alarms, and sticky notes.
* Live Digital Clock (`12h`/`24h`) with date/time reminder alarms, Web Audio chimes, full-screen wake alert, and 5-minute snooze.
* Built-in color-coded Sticky Notepad with optional Calendar date and Alarm pairing.

\---

\## \[v1.0.0] — 2026-12-09 (Standalone Spin-Out \& PWA Upgrade)

\### Added

\* \*\*Universal Email Triage \& Plug-In Bridge:\*\* Drag-and-drop `.eml`/`.msg`/`.mbox` file intake and raw email text parser supporting any mail provider, with automatic triage buckets (`Action`, `Follow-Up`, `Reference`, `Low`), `mailto:` quick-reply, and 1-click task conversion.

\* \*\*Save-Anywhere Local Storage Engine:\*\* Added `Save Workspace As...` (`window.showSaveFilePicker()`) and `Quick Save` direct file overwriting for desktop Chromium browsers, paired with automatic `.json` and `.csv` download fallback for mobile Safari/Chrome.

\* \*\*SiTa Lite AI:\*\* Built-in zero-latency local heuristic NLP engine for automatic due-date detection, urgency/category tagging, 3-bullet email summaries, and 1-click 3-step subtask generation.

\* \*\*Mobile PWA Portability:\*\* Added `manifest.json`, dual-mode `sw.js` + inline `Blob` Service Worker caching, iOS Safari `apple-mobile-web-app` tags, and native `beforeinstallprompt` \*\*Install App\*\* button.

\* \*\*Workspace Credentials \& Legacy Migration Modal:\*\* Added `sita\_profile\_v1` customization and 1-click import for legacy `reginald\_todo\_\*` browser storage.

\* \*\*Cloudflare Pages Edge Suite:\*\* Added `launch.html` showcase page and `\_redirects` short links (`/launch`, `/hub`, `/go/li`, `/go/yt`).



\### Changed

\* Decoupled \*\*Simple To-Do Assistant v13\*\* out of `reginaldcoronado.github.io/todo/` into standalone repository `reginaldcoronado/sita` and reset semantic versioning to `v1.0.0`.

\* Migrated all `localStorage` keys from `reginald\_todo\_\*` to white-label `sita\_\*` namespaces.



\---



\## \[v0.13.0-lineage] — Prior Milestone Lineage (Simple To-Do Assistant v1–v13)

\* Inherited complete single-file core (\~56 KB baseline): Live Summary Stats Bar (`Xh Ym` focus duration), customizable Pomodoro timer with Daily Goal bar and auto-cycle, Web Audio chime, nested subtasks, searchable notes, daily/weekly recurring tasks, drag-and-drop reordering, keyboard shortcuts, light/dark themes, `@media print` styling, and JSON/CSV backup/restore.

