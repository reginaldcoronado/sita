# \# SiTa — Smart Integrated Task \& Triage Assistant (`v1.0.0`)

# 

# \[![Live on Cloudflare Pages](https://img.shields.io/badge/Cloudflare%20Pages-sita--dxk.pages.dev-10b981?style=flat-square)](https://sita-dxk.pages.dev/)

# \[!\[PWA Ready](https://img.shields.io/badge/PWA-Android%20%26%20iOS%20Ready-3b82f6?style=flat-square)](https://sita.pages.dev/)

# \[!\[License: MIT](https://img.shields.io/badge/License-MIT-f59e0b?style=flat-square)](LICENSE)

# 

# \*\*SiTa (`v1.0.0`)\*\* is a zero-dependency, offline-first Progressive Web App (PWA) spun out from \*\*Simple To-Do Assistant v13\*\* into an independent productivity workspace. It combines a full task and Pomodoro focus engine with \*\*Universal Email Triage\*\*, \*\*Save-Anywhere local storage\*\*, and \*\*SiTa Lite AI\*\*.

# 

# \---

# 

# \## Core Capabilities

# 

# 1\. \*\*Task \& Pomodoro Focus Engine (v13 Baseline):\*\*

# &#x20;  \* Live Summary Stats Bar tracking active tasks, completed tasks, completion percentage, Pomodoro sessions, and total focus duration (`Xh Ym`).

# &#x20;  \* Customizable Focus / Short Break / Long Break durations, Daily Goal progress bar, auto-cycle toggle, Web Audio chime, nested subtasks, notes, daily/weekly recurring tasks, drag-and-drop sorting, and keyboard shortcuts (`Alt+N`, `Alt+P`, `Alt+T`).

# 2\. \*\*Universal Email Triage \& Plug-In Bridge:\*\*

# &#x20;  \* Drag-and-drop `.eml` / `.msg` / `.mbox` files or paste raw email threads from \*\*any\*\* provider (Gmail, Outlook, Yahoo, Proton, Apple Mail) to auto-classify (`Action`, `Follow-Up`, `Reference`, `Low`) and convert into actionable tasks.

# 3\. \*\*Save-Anywhere Local Storage Engine:\*\*

# &#x20;  \* Uses the native File System Access API (`window.showSaveFilePicker()`) on desktop Chromium browsers to write/overwrite `sita-workspace.json` directly into any local folder, USB drive, or synced OneDrive/Google Drive directory, with automatic mobile `.json` / `.csv` download fallback.

# 4\. \*\*SiTa Lite AI (On-Device Heuristic NLP):\*\*

# &#x20;  \* Instant zero-latency local parser that auto-detects urgency, due dates (\*today\*, \*tomorrow\*, \*next week\*), categories, 3-bullet email summaries, and 3-step subtask breakdowns completely offline.

# 5\. \*\*Mobile PWA Portability:\*\*

# &#x20;  \* Includes `manifest.json` and dual-mode `sw.js` Service Worker caching for one-tap \*\*Add to Home Screen\*\* installation on Android and iOS.

# 

# \---

# 

# \## White-Label `localStorage` Schema

# 

# \* `sita\_tasks\_v1` — Task items, subtasks, notes, and per-task Pomodoro counters

# \* `sita\_pomo\_stats\_v1` / `sita\_pomo\_config\_v1` — Focus telemetry and timer durations

# \* `sita\_emails\_v1` — Universal Email Triage queue

# \* `sita\_profile\_v1` — Custom Workspace title, display name, and optional Hub link

# \* `sita\_theme\_v1`, `sita\_sort\_pref\_v1`, `sita\_auto\_cycle\_v1` — UI and workflow preferences

# 

# \---

# 

# \## Deployment (Cloudflare Pages \& GitHub Pages)

# 

# \* \*\*Build Command:\*\* \*(leave blank — zero build step)\*

# \* \*\*Build Output Directory:\*\* `/`

# \* \*\*Live Edge URL:\*\* \[https://sita.pages.dev/](https://sita.pages.dev/)

