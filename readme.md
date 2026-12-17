# HemoTrack — Hemodialysis Weight & Session Tracker

**HemoTrack** is a lightweight, offline-first Progressive Web App (PWA) designed specifically for **hemodialysis patients and caregivers**. It focuses on accurate **true body weight tracking** by deducting the exact weight of clothes and pocket items before every session.

[Open HemoTrack](https://kinship1.github.io/track_dialysis/)

---

## ✨ Key Features

- **Session-Based Pre & Post Logging:** Log your Pre-Dialysis weight before treatment and return later to save Post-Dialysis weight, feeling, and notes under the same session date.
- **Clothes & Items Deduction:** Select reusable presets (phone, wallet, jeans, kurta, jacket, shoes, etc.) or add a one-off extra weight to automatically calculate:
  $$\text{True Body Weight} = \text{Raw Scale Weight} - \sum(\text{Selected Items})$$
- **Editable Wardrobe with Photos:** Add, edit, or remove clothing/item presets with photos. Images are automatically resized/compressed (`200×200px` JPEG) to stay fast and lightweight in local storage.
- **Interdialytic Weight Gain (IDWG) Tracking:** Automatically compares Pre-Dialysis True Weight to the previous session's Post-Dialysis True Weight and plots it on a clean bar chart.
- **Dry Weight History & Chart:** Track target dry weight adjustments prescribed by your nephrologist over time with a trend line chart.
- **Consecutive Cramps Clinical Alert:** Automatically flags if cramps are reported in **2+ consecutive sessions**, prompting you to check or discuss your dry weight with your dialysis unit.
- **100% Private & Offline-First:** All data stays locally on your phone (`localStorage`). No accounts, no cloud servers, and no tracking.
- **Full Backup & Restore:**
  - Export/import `.json` backups (includes sessions, dry weight history, and wardrobe items with photos) to easily move data to a new phone.
  - Export `.csv` spreadsheets to share with your doctor or clinic.

---

## 📱 How to Install on Android (as an App)

1. Open `https://kinship1.github.io/track_dialysis/` in **Google Chrome** on your Android phone.
2. Tap the **three dots menu (⋮)** in the top-right corner.
3. Tap **Install app** (or **Add to Home screen**).
4. Confirm—**HemoTrack** will appear on your home screen, launch full-screen, and work completely offline.

---

## 🗂️ Repository Structure

| File            | Purpose                                                                 |
| :-------------- | :---------------------------------------------------------------------- |
| `index.html`    | Complete self-contained application (UI, styles, logic, and SVG charts) |
| `manifest.json` | Web App Manifest for Android home screen installation                   |
| `sw.js`         | Service Worker for offline caching                                      |

---

## 🔒 Privacy & Data Safety

Because all patient data is stored locally in the browser on your device, clearing Chrome's site data or losing the phone will erase your history. **Use the Backup tab regularly to export a `.json` backup file.**

---

## ⚠️ Medical Disclaimer

HemoTrack is a personal tracking utility and **does not provide medical advice**. Always consult your nephrologist or dialysis care team before making any changes to your dry weight, fluid allowance, or treatment plan.
