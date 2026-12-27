<div align="center">

# Aditthan J K — Applied AI & Product Engineering Portfolio

**Built for AI, Wired for Business — local-first AI tools, zero-drift FinTech systems, and deep learning forensics.**

[![Portfolio CI](https://github.com/Aditthan-07/My-Portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/Aditthan-07/My-Portfolio/actions/workflows/ci.yml)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Vercel](https://img.shields.io/badge/Live-aditthanjk.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://aditthanjk.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](LICENSE)

[Key Features](#-key-features--architecture) · [Featured Projects](#-featured-projects) · [Project Structure](#-project-structure) · [Local Setup](#-local-setup) · [Author](#-author)

</div>

---

I am **Aditthan J K**, a Pre-Final Year Computer Science & Engineering (AI & ML) undergraduate at **Sri Krishna College of Technology (SKCT)**, Coimbatore (`CGPA: 8.04 / 10.0`). My focus sits at the intersection of applied machine learning, deterministic backend engineering, and fast, human-centric product execution.

This repository powers my live developer portfolio at **[aditthanjk.vercel.app](https://aditthanjk.vercel.app)**. Built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, and **Tailwind CSS v4**, it brings together interactive engineering project demos, a full-text research showcase, technical MDX articles, and downloadable resume assets in a static-first layout.

---

## ✨ Key Features & Architecture

- **Next.js 16 App Router & Hybrid Rendering:** Serves pre-rendered static views (`/` and `/blog/[slug]` via `generateStaticParams`) alongside on-demand routes (`/blog`, OpenGraph image routes) with React Strict Mode enabled.
- **Content-Collections MDX Blog Engine:** Compiles `.mdx` engineering writeups (`content/*.mdx`) via `@content-collections/mdx`, `remark-gfm`, and custom `remarkCodeMeta` code-block parsing (`src/lib/remark-code-meta.ts`) with `shiki` / `rehype-pretty-code`.
- **MagicUI Animations & Responsive Dock UI:** Combines lightweight Framer Motion transitions (`blur-fade.tsx`), an ambient `FlickeringGrid` header background (`flickering-grid.tsx`), a floating bottom navigation `Dock` (`dock.tsx`), light/dark theme switching (`next-themes`), and an interactive research paper modal (`research-paper-modal.tsx`).
- **Hardened Security Headers (`next.config.mjs`):** Enforces `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Permissions-Policy: camera=(), microphone=(), geolocation=()` across all `/:path*` routes.
- **SEO, OpenGraph & Automated CI:** Configures canonical metadata, `summary_large_image` Twitter/OpenGraph cards (`opengraph-image.tsx`), search-crawler directives (`src/app/layout.tsx`), and a GitHub Actions workflow (`.github/workflows/ci.yml`) running `npm run build`, `npx tsc --noEmit`, and `npm run lint` on every push and PR to `main`.

---

## 🚀 Featured Projects

| # | Project | Stack | Repository |
| :---: | :--- | :--- | :--- |
| 1 | **MailBrief** — Local-first multi-account AI email client (`v1.0.0`, isolated Llama-3.2-3B worker, Windows Hello lock, pooled IMAP/SMTP) | Python 3.13, FastAPI, LangGraph, llama.cpp, Windows Hello, IMAP/SMTP | [Aditthan-07/MailBrief](https://github.com/Aditthan-07/MailBrief) |
| 2 | **PixelTruth** — Dual-transformer (ViT + Swin) synthetic image forensics & saliency heatmap research | Python, Flask, PyTorch, Hugging Face Transformers | [Aditthan-07/Pixel-Truth](https://github.com/Aditthan-07/Pixel-Truth) |
| 3 | **PocketLedger** — Order-to-audit manufacturing & GST ERP with 64-bit integer-paisa arithmetic | Python, FastAPI, SQLAlchemy, React, TypeScript, Tailwind CSS | [Aditthan-07/Pocket-ledger-erp](https://github.com/Aditthan-07/Pocket-ledger-erp) |
| 4 | **EquiLedger-Expense-Engine** — Zero-drift minor-unit group splitting, greedy cash-flow compression & UPI QR | Python, FastAPI, SQLite, React, TypeScript, Tailwind CSS | [Aditthan-07/EquiLedger-Expense-Engine](https://github.com/Aditthan-07/EquiLedger-Expense-Engine) |
| 5 | **FinSight AI** — Offline 5-axis solvency audit, Scikit-Learn Random Forest equity engine & Android APK | React Native, Expo SDK 51, FastAPI, Scikit-Learn, TypeScript | [Aditthan-07/Investor_App](https://github.com/Aditthan-07/Investor_App) |
| 6 | **RAG-CLI** — Offline semantic document ingestion & cosine similarity retrieval over ChromaDB | Python, LangChain, ChromaDB, Sentence-Transformers | [Aditthan-07/Rag-CLI](https://github.com/Aditthan-07/Rag-CLI) |
| 7 | **Aura** — Local-first habit & schedule tracker with advance OS alarm notifications | React Native, Expo SDK, AsyncStorage, TypeScript | [Aditthan-07/Aura](https://github.com/Aditthan-07/Aura) |
| 8 | **SpiderVerse** — 2D pendulum web-swinging physics engine with combat waves & Web Audio cues | HTML5 Canvas, JavaScript (ES6+), Web Audio API, Netlify | [Aditthan-07/Spiderverse](https://github.com/Aditthan-07/Spiderverse) |
| 9 | **Slither King** — Object-oriented desktop arcade engine with modular loop & obstacle generation | Java, Java Swing, OOP Architecture | [Aditthan-07/SlitherKing](https://github.com/Aditthan-07/SlitherKing) |
| 10 | **CSK-Fan-Hub** — Interactive cricket tribute portal with roster filters, milestones & media controls | HTML5, CSS3, JavaScript (ES6+), Netlify | [Aditthan-07/CSK-Fan-Hub](https://github.com/Aditthan-07/CSK-Fan-Hub) |

---

## 📁 Project Structure

```text
My-Portfolio/
├── .github/
│   └── workflows/
│       └── ci.yml                       # Next.js build, tsc, and ESLint CI
├── content/                             # Technical MDX blog posts
│   ├── offline-rag-with-chromadb.mdx
│   ├── offline-solvency-radar.mdx
│   └── pixel-truth-dual-transformer.mdx
├── public/
│   ├── docs/                            # Archived paper & resume copies
│   ├── fonts/                           # Local ClashDisplay & CabinetGrotesk fonts
│   ├── images/                          # Profile avatar assets
│   ├── projects/                        # Project demo videos & architecture diagrams
│   ├── pixel-truth-paper.md             # Full research paper markdown
│   └── resume.pdf                       # Latest downloadable resume PDF
├── src/
│   ├── app/
│   │   ├── blog/                        # Blog index, dynamic [slug], and OG routes
│   │   ├── globals.css
│   │   ├── layout.tsx                   # Metadata, SEO, theme & FlickeringGrid layout
│   │   ├── not-found.tsx
│   │   ├── opengraph-image.tsx
│   │   └── page.tsx                     # Home portfolio view
│   ├── components/
│   │   ├── magicui/                     # BlurFade, Dock, FlickeringGrid
│   │   ├── mdx/                         # CodeBlock & MediaContainer
│   │   ├── section/                     # Projects, Research, Skills & Contact sections
│   │   ├── ui/                          # Radix/shadcn-style primitives
│   │   ├── navbar.tsx
│   │   ├── project-card.tsx
│   │   ├── research-paper-modal.tsx
│   │   ├── top-header.tsx
│   │   └── welcome-screen.tsx
│   ├── data/
│   │   └── resume.tsx                   # Centralized portfolio, skills & 10-project data
│   ├── lib/
│   │   ├── pagination.ts
│   │   ├── remark-code-meta.ts
│   │   └── utils.ts
│   └── mdx-components.tsx
├── content-collections.ts               # MDX schema & remark/rehype compilation
├── next.config.mjs                      # Content Collections wrapper & security headers
├── package.json
└── tsconfig.json
```

---

## 🛠️ Local Setup

**Prerequisites:** Node.js `18+` (CI runs Node `22`) and `npm`.

```bash
# 1. Clone the repository
git clone https://github.com/Aditthan-07/My-Portfolio.git
cd My-Portfolio

# 2. Install dependencies
npm install

# 3. Start the local development server (http://localhost:3000)
npm run dev

# 4. Run production build, typecheck, and lint
npm run build
npx tsc --noEmit
npm run lint
```

---

## 👤 Author

**Aditthan J K** — Pre-Final Year B.E. CSE (AI & ML), SKCT Coimbatore

- **Portfolio:** [aditthanjk.vercel.app](https://aditthanjk.vercel.app)
- **GitHub:** [github.com/Aditthan-07](https://github.com/Aditthan-07)
- **LinkedIn:** [linkedin.com/in/aditthan-jk](https://www.linkedin.com/in/aditthan-jk)

---

<div align="center">
  <sub>Licensed under the <a href="LICENSE">MIT License</a>.</sub>
</div>
