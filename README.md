<div align="center">

# ✅ Tasks — Support &amp; Privacy

**The support and privacy site for Tasks, the simple, private to-do list for iPhone &amp; iPad.**

![Platform](https://img.shields.io/badge/platform-Web-informational?style=flat-square&color=6E48AA)
![HTML5](https://img.shields.io/badge/HTML5-single--page-E34F26?style=flat-square&logo=html5&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-4776E6?style=flat-square&logo=githubpages&logoColor=white)
![Stars](https://img.shields.io/github/stars/ahmetbostanciklioglu/tasks-support?style=flat-square&color=6E48AA)
![Last Commit](https://img.shields.io/github/last-commit/ahmetbostanciklioglu/tasks-support?style=flat-square&color=4776E6)

</div>

## 📖 Overview

This repository hosts the public **support and privacy policy page** for **Tasks**, an iOS to-do app for iPhone and iPad. It is a single self-contained `index.html` — no build step, no framework, no external assets — served as a static site via GitHub Pages. The page presents the app's feature highlights, a frequently asked questions section, and a full privacy policy stating that Tasks collects no data and stores everything on-device.

## ✨ Features

- **Single-file static page** — everything lives in one `index.html` with inline CSS and an inline SVG app-icon logo; no dependencies to install.
- **Feature highlights grid** — cards describing the app's capabilities: fast capture, priorities, due dates, search &amp; sort, progress, and on-device privacy.
- **FAQ section** — collapsible `<details>` accordions answering common questions about pricing, storage, sync, and due dates.
- **Privacy policy** — a "No data collected" statement covering on-device-only storage (SwiftData), no accounts, no tracking, and no third parties.
- **Contact support** — a mailto call-to-action linking to the developer's email.
- **Responsive, App-styled design** — indigo gradient hero, system font stack, and a mobile-friendly layout with `.nojekyll` for clean GitHub Pages serving.

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/ahmetbostanciklioglu/tasks-support.git
cd tasks-support

# Open the page locally in your default browser
open index.html
```

The page is fully static, so you can also serve it with any static file server (for example `python3 -m http.server`) or publish it directly through **GitHub Pages** from the default branch.

## 📋 Requirements

- Any modern web browser (Chrome, Safari, Firefox, Edge).
- No build tools, package manager, or runtime required.
- For hosting: a GitHub Pages-enabled repository (the included `.nojekyll` file disables Jekyll processing).

## 🧑‍💻 Author

**Ahmet Bostancıklıoğlu** — [@ahmetbostanciklioglu](https://github.com/ahmetbostanciklioglu) · ahmetbostancikli@gmail.com

> ⭐ If this helped you, consider giving the repo a star!
