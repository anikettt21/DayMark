# DayMark

**12 everyday tools in one 100% offline, monochrome workspace for Android.**  
No ads. No accounts. No trackers. **Zero internet permission** — your data never leaves your phone.

[![Download APK](https://img.shields.io/badge/DOWNLOAD-APK-22C55E.svg?style=for-the-badge&logo=android&logoColor=white&labelColor=0F172A)](https://github.com/anikettt21/DayMark/releases/latest)
[![Latest Release](https://img.shields.io/github/v/release/anikettt21/DayMark.svg?style=for-the-badge&color=3B82F6&labelColor=0F172A&label=LATEST%20RELEASE&cacheSeconds=300)](https://github.com/anikettt21/DayMark/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/anikettt21/DayMark/total.svg?style=for-the-badge&logo=github&logoColor=white&color=F59E0B&labelColor=0F172A&label=DOWNLOADS&cacheSeconds=300)](https://github.com/anikettt21/DayMark/releases)
[![Zero Internet](https://img.shields.io/badge/PRIVACY-100%25%20OFFLINE%20%C2%B7%20NO%20INTERNET-14B8A6.svg?style=for-the-badge&labelColor=0F172A)](https://github.com/anikettt21/DayMark)

---

## 12 Built-In Tools

### Productivity
- **Task Reminders** — Priorities, Overdue/Today/Upcoming/Done filters, quick deadline presets (`+1h`, Tonight, Tomorrow), sticky status-bar notifications with **Mark Done** & **Snooze**, and swipe-to-delete.
- **Habit Tracker** — Interactive 7-day dot strip, streak & best-streak tracking, **1/week Streak Freeze**, weekly completion rate, and shareable streak cards.
- **Focus Timer** — Minimalist monochrome dial, custom session labels, daily goal progress bar, auto-start 5m break toggle, and background completion alarms.
- **Event Countdowns** — Days until trips/exams/birthdays, annual repeat support (leap-year safe), pin to top, share countdowns, and one-tap **Send to Tasks**.

### Money
- **Spend Tracker** — Expenses & income across Cash, Bank Accounts, and Debit/Credit Cards, monthly budget tracking, wave chart, custom categories, search, swipe-to-delete, CSV export, and shareable **Spend Receipt** cards.
- **Group Split** — Equal or custom splits with live remaining validation, member management, simplified balances, card/bank settlements, and shareable summaries.
- **Subscriptions & Bills** — Track recurring expenses & income with due-date alerts, safe 29th–31st month clamping, one-tap **Mark Paid**, category picker, and card support.

### Utilities
- **Notes & Lists** — Plain notes and checklists with autosave, pinning, subtle paper color tints, duplicate, copy/share, checklist progress, and **Send to Tasks**.
- **Doc & OCR Scanner** — Offline CameraX + ML Kit text extraction, multi-page **Append Page**, tap-to-edit detected total → **Log Spend**, **Save as Note**, share text, and multi-page PDF export.
- **QR & Barcode** — **Scan** (default left tab) live via CameraX + bundled offline ML Kit or gallery images with smart actions (`Open Link`, `Pay via UPI`, Copy, Share, Save) — plus **Generate** for Text, URL, structured UPI, and Wi-Fi QR codes with PNG sharing & history.
- **Calculators** — Offline **EMI** (Years ↔ Months toggle), **SIP / Savings**, **Tip & Split**, and **Unit Converter** (Length, Weight, Temp, Data) with shareable summaries.
- **Secure Vault** — AES-256-GCM encryption backed by Android Keystore, biometric lock, built-in **Password Generator**, tag filters & search, **30s clipboard auto-clear**, screenshot blocking (`FLAG_SECURE`), and auto-lock on background.

---

## Design & Extras

- **Monochrome Ink & Paper UI** — Crisp editorial serif headlines, tabular numerals, smooth motion & subtle haptics, Light/Dark mode, and **4 calm palettes**: *Paper*, *Cream*, *OLED Pure Black*, and *Sage*.
- **8 Pure B&W Nothing-Style Home Screen Widgets** — *Daily Pulse (`4×2`)*, *Spend Ring (`2×2`)*, *Quick Spend (`4×1`)*, *Habit Dots (`2×2`)*, *Top Task (`2×2`)*, *Focus Dial (`2×2` circle)*, *Countdown (`2×1`)*, and *Quick Dock (`4×1`)*.
- **Daily Vibe & Monthly Wrapped** — 1-tap mood strip (*Locked in / Chill / Tired / Stressed*) + 7-day dot log, and a 4-slide **Monthly Wrapped** story viewer.
- **Shareable Story Cards** — Export `1080×1920` PNG cards for your **Spend Receipt**, **Habit Streak**, or **Daily Snapshot**.
- **Global Settings & Customization** — Multi-currency (`₹`, `$`, `€`, `£`, `¥`), Hide Amounts mode, optional **Biometric App Lock**, **Custom Home Grid** (pin top 3, hide, reorder), **Global Cross-Tool Search**, **Share-to-DayMark**, **App Shortcuts** (long-press icon), and **Local JSON Backup / Restore**.

---

## Permissions & Privacy

DayMark declares **zero `INTERNET`, zero `ACCESS_NETWORK_STATE`, and zero SMS permissions** (explicitly stripped in the merged release manifest).

| Permission | Used For |
| --- | --- |
| `CAMERA` | Offline Doc & OCR and QR/Barcode scanning only |
| `POST_NOTIFICATIONS` | Task, bill, and focus timer reminders |
| `SCHEDULE_EXACT_ALARM` | On-time deadline & focus alerts |
| `RECEIVE_BOOT_COMPLETED` | Restoring scheduled reminders after reboot |
| `USE_BIOMETRIC` | Unlocking Secure Vault and optional App Lock |

All data is stored locally on your device using Room (SQLite) and Android Keystore encryption.

---

## Tech Stack

- **Language:** Kotlin, Coroutines, Flow
- **Architecture:** MVVM, Single-Activity Navigation, ViewBinding
- **Storage & Security:** Room (SQLite), Android Keystore (AES-256-GCM), AndroidX Biometric
- **On-Device Vision:** CameraX, ML Kit Text Recognition & Barcode Scanning *(bundled offline)*
- **Background & UI:** Material Design 3, WorkManager, AlarmManager, RemoteViews Widgets
- **Release Hardening:** R8 shrinking, resource shrinking, package flattening & log stripping

---

## Install

1. Download the latest signed `.apk` from **[Releases](https://github.com/anikettt21/DayMark/releases/latest)**.
2. Open the APK on your Android device and allow **Install unknown apps** if prompted.
3. Since this app is distributed via GitHub instead of the Play Store, Google Play Protect may show a standard *"Unrecognized app"* prompt — tap **More details → Install anyway**.

> **Package ID:** `com.batron.daymark`  
> Always keep installing updates from this same GitHub Releases page so your data stays intact.

---

## Author

Built by [@anikettt21](https://github.com/anikettt21) · Free to use.
