IMglory Antidetect Browser

Contact IMglory.com for more details

# 🛡️ IMGlory AntiDetect Browser (v0.3.0)

> **The Ultimate Enterprise-Grade Anti-Detect Browser, Multi-Account Management System & Visual Automation Engine.**  
> *Bypass anti-bot systems, manage thousands of isolated digital identities, and automate web workflows seamlessly.*

[![Version](https://img.shields.io/badge/version-0.3.0-blue.svg?style=for-the-badge)](https://github.com/nandanveersharma-lab/antidetect-browser)
[![Node.js](https://img.shields.io/badge/node.js-%3E%3D20.0.0-brightgreen.svg?style=for-the-badge)](https://nodejs.org/)
[![Turborepo](https://img.shields.io/badge/monorepo-turborepo-EF4444.svg?style=for-the-badge)](https://turbo.build/repo)
[![Next.js](https://img.shields.io/badge/frontend-next.js_16-000000.svg?style=for-the-badge)](https://nextjs.org/)
[![NestJS](https://img.shields.io/badge/backend-nestjs_11-E0234E.svg?style=for-the-badge)](https://nestjs.com/)
[![Electron](https://img.shields.io/badge/desktop-electron-47848F.svg?style=for-the-badge)](https://www.electronjs.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg?style=for-the-badge)](LICENSE)

---

## 🚀 Overview

**IMGlory AntiDetect Browser** is a state-of-the-art, open-source anti-detection browser suite designed for multi-account management, web scraping, ad verification, affiliate marketing, and automated QA testing.

Unlike generic browsers that leak device parameters and trigger bot detection algorithms (Cloudflare, Akamai, Datadome, PerimeterX, Kasada), **IMGlory** provides **hardware-level fingerprint spoofing**, **per-profile sandbox isolation**, **silent proxy authentication**, and an **integrated visual no-code automation builder powered by Playwright**.

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                            IMGlory Desktop Dashboard                             │
├───────────────────────┬──────────────────────────────────────────────────────────┤
│ 👤 Profile Management │  • Chromium & Gecko Dual Engine                          │
│ 🛡️ Fingerprint Engine │  • WebGL / WebGPU / Canvas / Audio Noise Injection       │
│ 🌐 Proxy Infrastructure│  • Silent SOCKS5 / HTTP Proxy Auth Forwarding            │
│ ⚡ Automation Builder │  • Drag-and-Drop Workflow Visual Builder (Playwright)    │
│ ☁️ Workspaces & Sync   │  • Multi-Device Cloud Sync & Team Collaboration          │
└───────────────────────┴──────────────────────────────────────────────────────────┘
```

---

## 🔥 Key Features

### 🛡️ 1. Advanced Fingerprint Spoofing & Stealth Engine
Never get banned or flagged again. IMGlory overrides all low-level browser APIs to mirror real physical devices perfectly.

* **Dual Browser Engine:** Support for both **Chromium** and **Gecko (Firefox)** engines on a per-profile basis.
* **Custom Executable Paths:** Point profiles to custom Chrome, Firefox, or specialized Chromium binaries.
* **User-Agent & Navigator Spoofing:** Realistic OS-specific UA strings, hardware concurrency (`navigator.hardwareConcurrency`), memory (`navigator.deviceMemory`), platform, and languages.
* **Display & Graphics Spoofing:** Screen dimensions, color depth, pixel ratio, WebGL vendor/renderer spoofing, and WebGPU adapter/limits override.
* **Noise Injection Systems:**
  * **Canvas Noise:** Per-profile deterministic noise to prevent canvas fingerprinting.
  * **Audio Fingerprint Noise:** Randomized oscillator phase shift to obscure Web Audio API fingerprinting.
* **Network & Privacy Guard:**
  * **WebRTC Leak Protection:** Toggle between disable, fake IP injection, or default privacy policies.
  * **Timezone & Geolocation:** IANA timezone overrides (`America/New_York`, `Europe/London`, etc.) matching proxy location.
  * **Locale & Fonts:** Custom language headers and font list masking.
* **Real Device Presets & Consistency Health Validator:**
  * Built-in preset database generated from actual physical hardware.
  * **7-Point Health Validator Score:** Automated consistency analysis comparing Screen, Hardware, Timezone, Locale, WebRTC, Canvas, and Audio parameters before browser launch.

---

### 🌐 2. Enterprise Proxy Infrastructure & Silent Auth
Seamless proxy routing without intrusive native browser popup dialogs.

* **Multi-Protocol Support:** Full compatibility with **HTTP**, **HTTPS**, **SOCKS4**, **SOCKS4a**, and **SOCKS5**.
* **Silent Proxy Authentication:** Built-in local TCP forwarder and auto-injected extensions silently authenticate proxies in the background—no browser login modal prompts!
* **Proxy URL Auto-Parsing:** Support for `protocol://user:pass@host:port` format with single-click import.
* **Health & Speed Diagnostics:** Real-time proxy status checking, latency verification, and IP location lookup.
* **Bulk Management:** Import, tag, edit, export, and assign proxies per profile.

---

### ⚡ 3. Visual Automation & No-Code Script Builder
Automate complex browser interactions without writing a single line of code.

* **Drag-and-Drop Builder:** Visually build automated workflows that automatically synthesize production-ready **Playwright** scripts.
* **Multi-Step Actions Supported:**
  `navigate` | `click` | `type` | `wait` | `screenshot` | `scroll` | `hover` | `select` | `fill` | `press key`
* **Task Scheduler:** Schedule automation routines to run automatically at designated intervals or future timestamps.
* **Repeat & Loop Engine:** Execute workflows $N$ times with variable delays and dynamic inputs.
* **CDP (Chrome DevTools Protocol) Integration:** Connect directly to live running browser instances for real-time inspection.
* **Standalone Fallback Runner:** Automatically spawns lightweight headless Playwright instances if a profile isn't open.
* **Comprehensive Execution Logs:** Per-task execution history, screenshots, and stdout/stderr output tracking.

---

### 🔌 4. Custom Extension Management
Extend profile functionality with bespoke Chrome & Firefox web extensions.

* **Per-Profile Extensions:** Load unpacked or packed extensions (`.crx` / `.xpi`) independently per profile.
* **Native Proxy Auth Extensions:** Custom-engineered Chromium and Firefox background extensions injected automatically for transparent authentication.

---

### 💼 5. Team Workspaces, Cloud Sync & Access Control
Built for solopreneurs, growth agencies, and enterprise teams.

* **Cloud Sync Engine:** Synchronize profiles, cookies, local storage, proxy configurations, and automation scripts across machines.
* **Role-Based Access Control (RBAC):** Admin and Member role permissions with multi-tenant workspaces.
* **Local Offline Mode:** Auto-provisioned offline user state for instant desktop operation without an external server dependency.

---

### 🖥️ 6. Cross-Platform Desktop App (Electron)
* **Native Windows Installer & Portable Executable:** NSIS installer (`.exe`) and standalone portable builds.
* **Embedded Next.js 16 UI:** Ultra-responsive web dashboard running natively inside Electron.
* **Automated Silent Local Server:** Embedded NestJS REST API started automatically upon application launch.
* **Enterprise Security:** ASAR bundle protection, UAC privilege elevation support (`elevate.exe`), and built-in auto-updater.

---

## 🏗️ Monorepo Architecture

IMGlory AntiDetect Browser is structured as an enterprise **Turborepo** monorepo containing 3 core applications and 12 modular packages:

```
antidetect-browser/
├── apps/
│   ├── api/             # NestJS REST API Server (Profiles, Fingerprints, Automation, Proxies, Sync)
│   ├── desktop/         # Electron Desktop Shell (NSIS Installer, Local API Orchestrator)
│   └── web/             # Next.js 16 App Router Frontend Dashboard
├── packages/
│   ├── automation/      # Playwright execution engine & visual step parser
│   ├── browser-core/    # Browser launcher, process controller & CDP wrapper
│   ├── database/        # Prisma ORM schema & client (SQLite / PostgreSQL)
│   ├── extensions/      # Proxy auth extension generators (Chrome & Firefox)
│   ├── fingerprints/    # Hardware fingerprint generator, presets & health validator
│   ├── profile-engine/  # Profile storage isolation & persistence manager
│   ├── proxy-engine/    # Local TCP silent proxy authentication forwarder
│   ├── shared-types/    # TypeScript interfaces & DTO definitions
│   ├── shared-ui/       # Shared UI components & design system
│   ├── shared-utils/    # Utility functions, crypto & validators
│   ├── sync-engine/     # Multi-device cloud sync manager
│   └── updater/         # Desktop application auto-update service
└── android-app/         # Mobile companion app scaffold
```

---

## ⚡ Quick Start Guide

### Prerequisites
* **Node.js**: `v20.0.0` or higher
* **npm**: `v11.0.0` or higher

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/nandanveersharma-lab/antidetect-browser.git
cd antidetect-browser
npm install
```

### 2. Database Setup & Seeding

Initialize the local SQLite database schema via Prisma:

```bash
npm run db:generate --workspace=@antidetect/database
npm run db:push --workspace=@antidetect/database
npm run db:seed --workspace=@antidetect/database
```

### 3. Launch Development Environment

Start the entire stack (Web Dashboard + NestJS API Server) concurrently:

```bash
npm run dev
```

* **Web Dashboard:** [http://localhost:3000](http://localhost:3000)
* **REST API:** [http://localhost:3001](http://localhost:3001)

---

## 📦 Building Production Bundles

### Build Web & API Services
```bash
npm run build
```

### Package Desktop App (Electron)
```bash
# Windows (.exe installer & portable)
npm run build:desktop:win

# macOS
npm run build:desktop:mac

# Linux
npm run build:desktop:linux
```

---

## 🐳 Docker Support

Deploy the API server and Web dashboard instantly using Docker Compose:

```bash
docker-compose up -d --build
```

---

## 📊 Feature Comparison Matrix

| Feature | Generic Browser | Basic Anti-Detect | IMGlory AntiDetect Browser |
| :--- | :---: | :---: | :---: |
| **Canvas / Audio Noise Spoofing** | ❌ | ⚠️ Basic | ✅ Advanced Per-Profile |
| **WebGL & WebGPU Override** | ❌ | ⚠️ Limited | ✅ Hardware-Matched Presets |
| **Silent Proxy Auth (No Popup)** | ❌ | ❌ | ✅ Built-in TCP Forwarder |
| **Visual Drag & Drop Automation** | ❌ | ❌ | ✅ Playwright Visual Builder |
| **Gecko & Chromium Engine Support**| ❌ | ❌ | ✅ Dual Engine per Profile |
| **Fingerprint Health Scoring** | ❌ | ❌ | ✅ 7-Vector Validator |
| **Cloud Sync & Workspaces** | ⚠️ Sync | 💰 Paid Only | ✅ Integrated Monorepo Engine |
| **Open Source Architecture** | ❌ | ❌ | ✅ 100% Extensible |

---

## 🤝 Contributing

Contributions are welcome! Please feel free to open an Issue or submit a Pull Request.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<p center="align">
Made with ❤️ by <strong>nandanveersharma-lab</strong>
</p>
