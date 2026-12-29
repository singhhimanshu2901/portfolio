# Himanshu Singh — 3D Developer Portfolio

<p align="left">
  <a href="https://singhhimanshu2901.vercel.app/"><img src="https://img.shields.io/badge/Live-Portfolio-22D3EE?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Portfolio" /></a>
  <a href="https://github.com/singhhimanshu2901"><img src="https://img.shields.io/badge/GitHub-singhhimanshu2901-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/singhhimanshu2901/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://pypi.org/user/singhhimanshu2901/"><img src="https://img.shields.io/badge/PyPI-Packages-3775A9?style=for-the-badge&logo=pypi&logoColor=white" alt="PyPI" /></a>
  <a href="https://dev.to/singhhimanshu2901"><img src="https://img.shields.io/badge/Dev.to-Articles-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="https://leetcode.com/u/singhhimanshu2901/"><img src="https://img.shields.io/badge/LeetCode-450%2B-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
</p>

A fast, zero-build, SEO-optimized 3D developer portfolio built for **Himanshu Singh** — pre-final year B.Tech CSE (AI & ML) student at Pranveer Singh Institute of Technology, Kanpur (Class of 2028).

**Live Site:** [https://singhhimanshu2901.vercel.app/](https://singhhimanshu2901.vercel.app/)

---

## Highlights

- **Full-Viewport 3D Particle Field:** Interactive Three.js background with pointer-follow glow, smooth camera parallax, and scroll depth.
- **21st.dev-Inspired UI & Motion:** Obsidian dark studio theme, glassmorphic floating pill navbar, Framer Motion-inspired spring reveals, 3D tilt + spotlight project cards, and magnetic buttons.
- **Custom Circular Cursor:** Smooth trailing ring and glowing center dot for desktop/fine-pointer devices.
- **Interactive Architecture Modals:** Click any featured project card to inspect its system pipeline, engineering highlights, tech stack, and direct GitHub source link.
- **Live Filtering:** Filter projects by domain (`AI & CV`, `LLM Infra`, `Trust & Safety`), skills by category, and certifications by live keyword search.
- **One-Click Contact Actions:** Copy email/phone with toast feedback, local inquiry composer, and direct links to GitHub & LinkedIn.
- **Technical SEO & AI Discoverability:**
  - Complete `<meta>`, Open Graph, Twitter Card, and `canonical` tags.
  - `schema.org/Person` JSON-LD structured data with `sameAs`, `knowsAbout`, and `hasCredential`.
  - Semantic HTML5 + `aria-label` accessibility + `<noscript>` fallback for non-JS crawlers.
  - Bundled `robots.txt`, `sitemap.xml`, and `llms.txt` for Google Search crawlers and AI agents (ChatGPT, Perplexity, Claude, Cursor).

---

## Featured Projects

| Project | Type | Summary | Source |
| --- | --- | --- | --- |
| **OmniSurv-AI** | B.Tech Major Project | Privacy-first CCTV forensic search with YOLOv11, ByteTrack, CLIP embeddings in Qdrant, PostgreSQL, MinIO, and a 6-node LangGraph agent (local LLM). | [GitHub](https://github.com/singhhimanshu2901/OmniSurv-AI) |
| **free-llm-router** | Open-Source PyPI (`v0.3.1`) & Docker | Resilient LLM fallback router across Gemini, Groq, and OpenRouter with multi-key rotation, 429 cooldown tracking, TTL caching, chaos testing, and CI/CD (Zenodo DOI). | [GitHub](https://github.com/singhhimanshu2901/free-llm-router) • [PyPI](https://pypi.org/user/singhhimanshu2901/) |
| **VeriShield** | Hackathon Project | Hybrid fake social media profile detector combining LightGBM (Tier-1) and Gemini 2.5 Flash (Tier-2) with Playwright ingestion, Pydantic validation, and 5-table audit logs. | [GitHub](https://github.com/singhhimanshu2901/VeriShield) |

---

## Tech Stack

- **UI & Styling:** HTML5, Tailwind CSS (CDN v3.4.17), Space Grotesk, Inter, JetBrains Mono, Lucide Icons
- **3D & Motion:** Three.js (`r128`), custom spring-physics reveal & 3D tilt/spotlight engine
- **SEO & Discovery:** JSON-LD (`schema.org/Person`), Open Graph, Twitter Cards, `robots.txt`, `sitemap.xml`, `llms.txt`
- **Deployment:** Zero build step — hosted on Vercel

---

## Repository Structure

```text
portfolio/
├── index.html      # Complete self-contained portfolio (UI, Three.js, SEO, JSON-LD)
├── og-image.png    # Social preview & JSON-LD profile image
├── robots.txt      # Crawler directives pointing to sitemap.xml
├── sitemap.xml     # XML sitemap for search indexing
├── llms.txt        # Concise Markdown portfolio summary for AI agents & LLMs
└── README.md       # Project documentation