<div align="center">

# Aditthan J K — Developer Portfolio

**Built for AI, Wired for Business — applied ML systems, full-stack web & mobile builds, and forensic research.**

[![Portfolio CI](https://github.com/Aditthan-07/My-Portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/Aditthan-07/My-Portfolio/actions/workflows/ci.yml)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Vercel](https://img.shields.io/badge/Vercel-Live_Site-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://aditthanjk.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B?style=for-the-badge)](LICENSE)

[Architecture](#-key-features--architecture) · [Project Structure](#-project-structure) · [Local Setup](#-local-setup) · [Author](#-author)

</div>

---

Source repository for **[aditthanjk.vercel.app](https://aditthanjk.vercel.app)** — the personal portfolio of **Aditthan J K**, a Pre-Final Year B.E. CSE (AI & ML) student at **Sri Krishna College of Technology (SKCT)** (`CGPA: 8.04 / 10.0`). Built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, and **Tailwind CSS v4**, featuring video-backed project demos, an interactive research paper viewer, MDX engineering writeups, and downloadable resume assets.

---

## ✨ Key Features & Architecture

- **Next.js 16 App Router:** Hybrid static and dynamic routing across `/` and `/blog/[slug]` (`generateStaticParams`), wrapped in React Strict Mode.
- **MDX Blog Engine:** Compiles `content/*.mdx` via `@content-collections/mdx`, `remark-gfm`, and custom code-block metadata (`src/lib/remark-code-meta.ts`) with `shiki` / `rehype-pretty-code`.
- **MagicUI & Theme System:** Smooth `BlurFade` transitions, `FlickeringGrid` header backdrop, floating bottom `Dock` navigation, `next-themes` dark/light toggle, and an interactive research modal.
- **Security Headers (`next.config.mjs`):** Applies `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, and strict `Permissions-Policy` across all routes.
- **SEO, OpenGraph & CI:** Canonical metadata (`src/app/layout.tsx`), dynamic OG image generation (`opengraph-image.tsx`), and automated GitHub Actions CI (`.github/workflows/ci.yml`) running build, `tsc`, and ESLint checks.

---

## 📁 Project Structure

```text
My-Portfolio/
├── .github/workflows/ci.yml      # Next.js build, tsc, and ESLint workflow
├── content/                      # MDX technical blog articles
├── public/
│   ├── docs/                     # Archived resume & research paper copies
│   ├── fonts/                    # Local ClashDisplay & CabinetGrotesk fonts
│   ├── images/                   # Profile avatar assets
│   ├── projects/                 # Project demo videos & architecture SVGs
│   ├── pixel-truth-paper.md      # Full research paper manuscript
│   └── resume.pdf                # Latest resume PDF
├── src/
│   ├── app/                      # App Router pages, layouts, globals & OG routes
│   ├── components/
│   │   ├── magicui/              # BlurFade, Dock, FlickeringGrid
│   │   ├── mdx/                  # CodeBlock & MediaContainer
│   │   ├── section/              # Projects, Research, Skills & Contact sections
│   │   └── ui/                   # Radix/shadcn-style UI primitives
│   ├── data/resume.tsx           # Centralized portfolio, skills & project data
│   ├── lib/                      # Pagination, remark code meta & class helpers
│   └── mdx-components.tsx        # Custom MDX component mappings
├── content-collections.ts        # Content Collections MDX schema & plugins
├── next.config.mjs               # Content Collections wrapper & HTTP headers
└── package.json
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
