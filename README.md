# 🏗️ Site Inspection & Snag List App

A free, offline-first, zero-backend **Site Inspection & Snag List** application built for civil engineers, site inspectors, QA/QC engineers, and construction contractors. Designed with a high-contrast, CAD-inspired interface that adapts seamlessly between **mobile field use** and **desktop office reporting**.

---

## ✨ Key Features

- **100% Offline-First Architecture:** Powered by `IndexedDB` and a Service Worker (`PWA`), allowing full defect logging, photo capture, and report generation on active construction sites with zero internet connectivity.
- **Dual-Device Optimization:**
  - **Mobile Field Mode:** Thumb-friendly bottom navigation, large tap targets, quick `+ Log Snag` button, and direct rear-camera capture.
  - **Desktop / PC Mode:** Multi-column workspace with project sidebar, sortable snag register, and slide-over inspection detail drawer.
- **Built-In Photo Markup & Before/After Tracking:**
  - Automatic image compression to keep local storage fast and lightweight.
  - Interactive HTML5 Canvas annotation tool to draw circles, arrows, lines, and callouts directly onto site photos.
  - Dedicated **Before** and **After / Rectified** photo slots for closeout verification.
- **Client-Ready Exports:**
  - **A4 PDF Inspection Report:** Auto-formatted cover header, inspector sign-off block, KPI summary, and structured snag table with embedded site photos.
  - **Excel (`.xlsx`) Register:** Multi-sheet workbook containing an executive summary and detailed snag log.
  - **JSON Backup & Restore:** Export and import project files to sync field data between a mobile phone and an office PC.
- **Light & Dark CAD Modes:** High-contrast daylight mode for outdoor visibility and dark mode for low-light or office review.

---

## 📁 Project Structure

```text
├── web/                  # Core Progressive Web App (HTML, CSS, JS, Manifest, SW)
│   ├── index.html        # Main responsive application shell
│   ├── styles.css        # Light/Dark themes & mobile/desktop layouts
│   ├── app.js            # IndexedDB storage, canvas markup, PDF/Excel exports
│   ├── manifest.json     # PWA installability configuration
│   └── sw.js             # Offline caching service worker
├── README.md             # Documentation
└── LICENSE               # MIT License
