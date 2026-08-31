# ☕ Beulah Artisan Café & Roastery

[![Build & Deploy](https://github.com/your-username/beulah-artisan-cafe/actions/workflows/deploy.yml/badge.svg)](https://github.com/your-username/beulah-artisan-cafe/actions/workflows/deploy.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-amber.svg)](LICENSE)
[![W3C Valid HTML5](https://img.shields.io/badge/HTML5-Semantic%20Standard-E34F26.svg)](https://www.w3.org/TR/html52/)
[![AI-Powered](https://img.shields.io/badge/AI-Gemini%20%7C%20OpenAI%20%7C%20Local%20NLP-blueviolet.svg)](#-generative-ai-integration)
[![Automated QA Tests](https://img.shields.io/badge/Tests-25%2F25%20Passed%20(100%25)-10B981.svg)](docs/TEST_REPORT.md)

> **Next-Generation AI-Powered Café Ordering, Barista LLM & Document Intelligence Platform**  
> Handcrafted Brews, Warm Moments & Artisanal Pastries.

---

## 🌟 Highlights & Features

- **☕ 8-Dimension Coffee Customizer**: Live real-time pricing across size (8oz to 24oz), hot/iced temperature, plant milks, espresso extractions, sweetness slider (0–100%), artisanal syrups, and vanilla cold foams.
- **🤖 Barista Bella (AI Sommelier)**: Conversational AI barista recommending personalized coffee recipes, pastry pairings, and dietary guidance with 1-click cart insertion. Supports **Google Gemini 1.5 Flash**, **OpenAI GPT-4o-mini**, and an on-device local heuristic engine.
- **📄 Document Analyzer**: Upload nutritional PDFs, coffee origin certificates, and invoices to extract caffeine, calorie profiles, elevation (MASL), SCA cupping scores, and allergen alerts.
- **⚡ Live 4-Stage Order Tracker**: Real-time animated progress bar (*Received ➔ Extraction ➔ Steaming ➔ Ready*) with countdown timer and digital pickup pass.
- **🧪 In-Browser Automated Test Suite**: Built-in interactive test runner executing 25+ automated assertions with real-time pass/fail metrics and exportable QA reports.
- **⭐ Gold Loyalty Program & Favorites**: Points tracker, tier benefits, recent order history with 1-click reorder, and saved favorite drinks.

---

## 🚀 Quick Start Guide

### Option 1: Direct Browser Launch
Simply open `index.html` in any modern web browser:
```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

### Option 2: Run Local Development Server
```powershell
# Using the included PowerShell HttpListener
powershell.exe -ExecutionPolicy Bypass -File server.ps1
```
Open **`http://localhost:5500/`** in your browser.

---

## 📁 Project Architecture & Organization

```
beulah/
├── .github/
│   └── workflows/
│       └── deploy.yml            # Automated GitHub Actions Pages deployment
├── assets/                       # Visual assets, SVG icons, and imagery
├── css/
│   ├── main.css                  # Design tokens, color palette, glassmorphism
│   ├── components.css            # Header, hero, menu cards, customizer, cart
│   ├── responsive.css            # Mobile, tablet, and widescreen layouts
│   └── ai-tools.css              # AI Chatbot, Doc Analyzer & Test Runner styling
├── js/
│   ├── data.js                   # Master menu catalog, prices, and tasting notes
│   ├── state.js                  # Reactive observer state store with LocalStorage
│   ├── customizer.js             # Live coffee customization and pricing engine
│   ├── cart.js                   # Slide-out cart drawer, tips, and checkout
│   ├── tracker.js                # 4-stage live order status and countdown
│   ├── chatbot.js                # Barista Bella conversational chatbot controller
│   ├── docAnalyzer.js            # Nutritional & coffee certificate analyzer
│   ├── llmService.js             # Multi-mode LLM broker (Gemini, OpenAI, Local)
│   ├── testRunner.js             # In-browser automated QA testing suite
│   └── app.js                    # Main application bootstrap and wiring
├── docs/
│   ├── OBJECTIVES.md             # Formal project scope and business objectives
│   ├── TECH_STACK.md             # Detailed technology matrix with exact versions
│   ├── TEST_REPORT.md            # Quality assurance test report (100% pass)
│   └── PROJECT_DOCUMENTATION.md  # Comprehensive academic & technical whitepaper
├── .gitignore                    # Production git ignore rules
├── vercel.json                   # Vercel 1-click edge deployment configuration
├── netlify.toml                  # Netlify hosting and security headers
├── render.yaml                   # Render Cloud static site blueprint
├── server.ps1                    # Native local HTTP development server
├── README.md                     # Project overview and instructions
├── CONTRIBUTING.md               # Open-source contribution guidelines
├── LICENSE                       # MIT License
└── index.html                    # Semantic HTML5 single-page application
```

---

## 🌐 1-Click Free Cloud Deployments

| Platform | Deployment Instructions |
| :--- | :--- |
| **GitHub Pages** | Push repository to GitHub `main` branch. GitHub Actions will auto-deploy. |
| **Vercel** | Import repository to [Vercel](https://vercel.com). Zero config needed (`vercel.json` included). |
| **Netlify** | Import repository to [Netlify](https://netlify.com). Publish directory set to `.` (`netlify.toml` included). |
| **Render** | Create a Static Site on [Render](https://render.com) using `render.yaml`. |

---

## 📄 License
Distributed under the **MIT License**. See `LICENSE` for details.
