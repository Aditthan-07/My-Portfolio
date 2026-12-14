# Aditthan J K — Personal Developer & Applied AI Research Portfolio

[![CI](https://github.com/Aditthan-07/My-Portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/Aditthan-07/My-Portfolio/actions/workflows/ci.yml)
[![Next.js](https://img.shields.io/badge/Next.js-16.1.1-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2.3-blue?style=for-the-badge&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9.3-blue?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
[![Live Website](https://img.shields.io/badge/Live_Website-aditthanjk.vercel.app-success?style=for-the-badge&logo=vercel)](https://aditthanjk.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

> **"Built for AI, Wired for Business."**  
> 🌐 **Live Website:** [https://aditthanjk.vercel.app](https://aditthanjk.vercel.app)  
> A high-performance, responsive personal developer portfolio showcasing production-ready AI prototypes, full-stack mobile applications, and empirical deep learning research in synthetic media forensics.

---

## 🌟 Overview

I am **Aditthan J K**, a Pre-Final Year Computer Science Engineering student specializing in **Artificial Intelligence & Machine Learning** at **Sri Krishna College of Technology (SKCT)**, Coimbatore, India (CGPA: 8.28 / 10). 

This portfolio highlights my work bridging the gap between cutting-edge artificial intelligence models and high-performance, human-centric software products. It features an interactive, full-viewport welcome experience, sticky scroll continuity headers, dynamic theme switching, deep dive modal sheets for research publications, and interactive video demos for every major engineering project.

---

## 🔬 Featured Research

### **Pixel Truth: Dual-Transformer Ensemble with Local Texture and Frequency Saliency for Synthetic Media Attribution**
*Aditthan J K, Dr. S. Deepa (Under Peer Review, 2026)*

* **Core Problem:** Mitigating the vulnerability of standard CNN-based deepfake detectors to adversarial post-processing (JPEG compression, Gaussian noise, motion blur).
* **Novel Architecture:** Dual-branch parallel vision transformer combining:
  1. **Spatial Stream (Swin Transformer):** Analyzes spatial RGB patches and fine edge gradients.
  2. **Frequency Stream (Frequency-Domain ViT):** Analyzes Discrete Cosine Transform (DCT) & Fast Fourier Transform (FFT) spectrogram components to detect phase inconsistencies and generative frequency artifacts.
  3. **Cross-Attention Fusion & Grad-CAM Saliency:** Yields interpretable attribution heatmaps highlighting manipulated facial boundaries and artifact clusters.
* **Empirical Benchmarks:**
  - **91.8% Attribution Accuracy** & **0.942 AUC-ROC** on FaceForensics++ and Celeb-DF v2.
  - Robust against quality factor $Q=50$ JPEG re-compression with less than 4.1% performance degradation.
* **Paper & Assets:** Interactive SVG architecture diagram modal, full markdown manuscript, and PDF preprints integrated directly into the portfolio.

---

## 🚀 Featured Engineering Projects

| Project | Category | Key Stack | Highlights |
| :--- | :--- | :--- | :--- |
| **Pocket Ledger** | Full-Stack ERP & FinTech | Python, FastAPI, SQLAlchemy, React, TypeScript | Auditable order-to-audit snack manufacturing ERP with 64-bit integer-paisa arithmetic, GST engine, ReportLab PDF invoices, and OpenPyXL registers. |
| **PixelTruth** | AI Image Forensics & Research | Python, Flask, PyTorch, Hugging Face Transformers | Dual-transformer synthetic image detector (ViT + Swin) with input-gradient saliency heatmaps, peer-reviewed paper, and stateless REST API. |
| **FinSight AI** | Applied AI / Wealth Engine | React Native, Expo, FastAPI, Scikit-Learn | Offline 5-axis personal solvency audit, Random Forest equity allocation model, NIFTY 50 benchmarks, and standalone Android APK. |
| **RAG-CLI** | Semantic Search / CLI | Python, LangChain, ChromaDB, Sentence-Transformers | Terminal-based RAG tool ingesting PDF/TXT into local ChromaDB with offline cosine similarity retrieval. |
| **SpiderVerse** | Web Graphics / Physics | JavaScript (ES6+), HTML5 Canvas, Web Audio API | Realistic pendulum web-slinging kinematics, momentum conservation, enemy combat waves, and Spider-Sense cues. |
| **Aura** | Mobile Productivity | React Native, Expo, AsyncStorage, expo-notifications | Local-first task and habit tracker with zero cloud reliance and automated OS-level advance alarm notifications. |
| **Slither King** | Game Engineering | Java, Swing, Custom Game Loop | Clean OOP 2D arcade snake game, precise collision grid, and 60 FPS deterministic engine. |
| **CSK Fan Hub** | Web App / Sports Portal | HTML5, CSS3, JavaScript (ES6+), Netlify | Responsive tribute portal featuring tournament milestones, dynamic player statistics filtering, and custom media controls. |

---

## 🛠️ Technical Stack & Core Competencies

* **AI, Machine Learning & Data Systems:** Python, PyTorch, Hugging Face, Scikit-Learn, LangChain, ChromaDB, Explainable AI (Grad-CAM), ReportLab, OpenPyXL.
* **Full-Stack & Mobile Engineering:** TypeScript, JavaScript (ES6+), React, React Native, FastAPI, SQLAlchemy, Tailwind CSS, HTML5 Canvas, Streamlit.
* **Systems, DevOps & Tools:** Git, GitHub, Docker, Vercel, Netlify, VS Code, EAS Build, REST APIs.
* **Core Engineering Disciplines:** Object-Oriented Architecture, Data Structures & Algorithms, Design Patterns, Explainable AI (XAI), Responsive UI/UX Architecture.

---

## 🎨 Design System & UX Highlights

* **Full-Viewport Scroll-Driven Reveal:** Minimalist full-height introductory welcome hero screen with smooth scroll cues and parallax dismissal.
* **Persistent Scroll Continuity:** Sticky top header with smooth scroll-to-top functionality and internship readiness badge.
* **Floating Bottom Dock:** Modern macOS-inspired dock with quick section navigation, social links, resume download, and instant theme toggling.
* **Optimized Typography & Editorial Alignment:** Plus Jakarta Sans & Inter paired with justified editorial body copy for maximum readability.
* **Lightweight & High Performance:** 100% static generation for content pages, zero extraneous bundle weight, sub-second page transitions.

---

## 💻 Getting Started Locally

### Prerequisites
* **Node.js**: `v18.0.0` or higher
* **npm**: `v9.0.0` or higher

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Aditthan-07/My-Portfolio.git
   cd My-Portfolio
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Run the local development server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

4. **Build for production:**
   ```bash
   npm run build
   npm run start
   ```

---

## 📬 Contact & Connect

* **Author:** Aditthan J K
* **Email:** [aditthanjeganathan067@gmail.com](mailto:aditthanjeganathan067@gmail.com)
* **LinkedIn:** [linkedin.com/in/aditthan-j-k](https://www.linkedin.com/in/aditthan-j-k)
* **GitHub:** [github.com/Aditthan-07](https://github.com/Aditthan-07)
* **Location:** Madurai / Coimbatore, Tamil Nadu, India

---

## 📄 License

This project is licensed under the [MIT License](LICENSE.md) — feel free to use it for personal inspiration.
