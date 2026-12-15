# [The Academic CV That Gets You Hired](https://github.com/HugoBlox/hugo-theme-academic-cv)

[![Screenshot](.github/preview.webp)](https://hugoblox.com/templates/academic-cv?utm_source=github&utm_medium=readme&utm_content=preview)

<!-- TODO: Replace with a short demo video showing Hugo Chat generating an academic profile page -->
<!-- https://github.com/user-attachments/assets/REPLACE_ME -->

<h1 align="center">The Portfolio That Works While You Sleep</h1>

<p align="center">
  <strong>Your unfair advantage in academia.</strong><br/>
  Stop sending PDFs into the void. Build a living portfolio that boosts citations, attracts collaborators, and lands offers — all from simple Markdown files you own.<br/>
  Built on <a href="https://github.com/HugoBlox/kit">HugoBlox</a> — the open-source framework where AI generates your pages and you own everything as Markdown.
</p>

<p align="center">
  <a href="https://hugoblox.com/templates/academic-cv?utm_source=github&utm_medium=readme&utm_content=cta_top"><b>Deploy Free (60s)</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://hugo.chat/?utm_source=github&utm_medium=readme&utm_content=cta_top_academic-cv"><b>Customize with AI</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://hugoblox.com/templates/academic-cv?utm_source=github&utm_medium=readme&utm_content=demo">Live Demo</a>
</p>

<div align="center">

  <a href="https://github.com/HugoBlox/hugo-theme-academic-cv">
    <img src="https://img.shields.io/github/stars/HugoBlox/hugo-theme-academic-cv?label=Star&logo=github&style=flat-square&color=181717" alt="GitHub Stars">
  </a>
  <a href="https://discord.gg/z8wNYzb">
    <img src="https://img.shields.io/discord/722225264733716590?label=Discord&logo=discord&logoColor=white&style=flat-square&color=5865F2" alt="Discord">
  </a>
  <a href="https://github.com/HugoBlox/kit">
    <img src="https://img.shields.io/github/stars/HugoBlox/kit?label=HugoBlox&logo=github&style=flat-square&color=181717" alt="HugoBlox Stars">
  </a>

</div>

<p align="center">
  <sub>Part of the <a href="https://github.com/HugoBlox/kit"><strong>HugoBlox</strong></a> ecosystem · Trusted by <strong>150,000+</strong> researchers at <strong>MIT, Stanford, Google & NVIDIA</strong> · Rated <strong>4.9/5</strong> (official survey) · Since <strong>2016</strong></sub>
</p>

---

## Why This Template?

Most academic CVs are static PDFs that get lost in the pile. This is an **always-on portfolio** that works 24/7 to advance your career:

- **Students & grads** applying to top labs and industry roles — stand out with a living portfolio, not a flat PDF
- **Researchers** who want a citable online presence with publications, projects, and talks in one place
- **Faculty & PIs** showcasing their lab, group news, and team members
- **Anyone with publications** who wants auto-imported citations from BibTeX/DOI without manual formatting

> *"My citations went up 3x after switching to this template. Colleagues started finding my work through Google Scholar links back to my site. The BibTeX auto-sync is a lifesaver."*
> — **Dr. Li Zhang**, AI Research Scientist

> *"I set this up during a weekend and my PhD students had their profiles live by Monday. They just edit Markdown — no tickets to IT, no WordPress logins."*
> — **Prof. Sarah Chen**, Computer Science, ETH Zürich

<p align="center">
  <a href="https://hugoblox.com/templates/academic-cv?utm_source=github&utm_medium=readme&utm_content=cta_mid">
    <img src="https://img.shields.io/badge/⚡️%20Deploy%20Your%20CV%20in%2060s-7c3aed?style=for-the-badge" alt="Deploy this template" width="400">
  </a>
</p>

---

## Features

| Feature | Benefit |
| :--- | :--- |
| **BibTeX / DOI auto-import** | Drop in a `.bib` file — publication pages generated automatically with proper citations. |
| **Jupyter & RMarkdown** | Publish `.ipynb` notebooks as beautiful posts — code, outputs, and narrative intact. |
| **LaTeX math** | Native rendering for equations and technical writing. |
| **Markdown slides** | Present with reveal.js — math, syntax highlighting, diagrams, speaker notes. |
| **SEO & AI-ready** | Optimized for search engines and LLMs — your work gets found, cited, and recommended. |
| **AI page generation** | Describe what you need to [Hugo Chat](https://hugo.chat/?utm_source=github&utm_medium=readme&utm_content=features_academic-cv) — get structured pages with correct front matter instantly. |
| **Visual editor** | Drag-and-drop blocks in VS Code with [Ownable CMS](https://marketplace.visualstudio.com/items?itemName=ownable.ownable). No coding needed. |
| **Plain Markdown** | Every file is human-readable. No database, no lock-in, take your content anywhere. |
| **Free hosting** | Deploy to GitHub Pages, Netlify, Vercel, or Cloudflare — all free tier. |

---

## Build and run this repository locally

Use the existing lockfiles and pinned theme modules to preserve this site's appearance.

| Tool | Version | Purpose |
| :--- | :--- | :--- |
| Hugo **Extended** | **0.162.1** (pinned in `hugoblox.yaml`) | Site rendering, image processing, and the Tailwind pipeline |
| Go | **1.23.12** (in `.go-version`; modules declare a minimum of 1.19) | Download Hugo modules |
| Node.js | **22.x** (in `.node-version`) | Hugo's Node permission model and Tailwind CSS CLI |
| pnpm | **10.14.0** (in `package.json`) | Install the JavaScript dependencies reproducibly |
| Git | 2.x | Resolve Hugo modules |

`pnpm-lock.yaml` currently resolves Tailwind CSS/CLI 4.2.4, typography 0.5.19,
Pagefind 1.5.2, and Preact 10.29.1. A separate Sass, PostCSS, Python, or Ruby
installation is not required to build this site. Avoid Hugo 0.162.0: its empty-dictionary
regression crashes the theme's publication-link renderer with `assignment to entry in nil map`.
That regression is [fixed in 0.162.1](https://github.com/gohugoio/hugo/releases/tag/v0.162.1).

Install [Hugo Extended 0.162.1](https://github.com/gohugoio/hugo/releases/tag/v0.162.1),
[Go](https://go.dev/dl/), and [Node.js 22](https://nodejs.org/en/download), and ensure
`hugo`, `go`, `node`, and `git` are on your `PATH`. Go is needed even when Hugo
itself is already installed. The first build needs internet access for modules and
remote images/embed metadata.

From the repository root:

```bash
# Corepack uses the exact pnpm version declared in package.json.
corepack pnpm install --frozen-lockfile
go mod download all

# Production output, including the Pagefind search index, goes into public/.
corepack pnpm run build

# Start the live-reloading development server.
corepack pnpm run dev
```

Open <http://localhost:1313/>. Stop the server with `Ctrl+C`. Run the production
build once before starting the server to make the search index available locally;
rerun it after content changes when you want an updated search index. Hugo itself
live reloads content and styles. `hugo server --disableFastRender` is the equivalent
server command. If pnpm is already installed, `pnpm` can replace `corepack pnpm`.

For a production domain other than the configured example URL, supply the real URL:

```bash
hugo --gc --minify --baseURL https://YOUR-DOMAIN/
corepack pnpm run pagefind
```

The GitHub Pages workflow supplies the deployment URL automatically. Generated
`public/`, `resources/`, and `node_modules/` files are ignored by Git; keep `go.sum`
and `pnpm-lock.yaml` with the source. CI and Netlify use frozen lockfile installs.
The development container builds the same toolchain from the public Node and Go
images, rather than requiring access to a HugoBlox container registry image.

## GitHub Pages deployment

In **Settings → Pages → Build and deployment**, set **Source** to **GitHub Actions**.
Publishing the root of `main` as a branch runs Jekyll on the source files and can
display this README instead of the Hugo website.

Every push to `main` runs `.github/workflows/deploy.yml`: it gets the Pages URL,
calls the reusable Hugo build with the pinned toolchain, generates the Pagefind
index, and uploads `public/` as the `hugo-public` artifact. Deployment waits for
that build and publishes only that artifact to the `github-pages` environment.
The build checks that `public/index.html` exists and adds `.nojekyll` before
uploading. Pull requests run the build without requiring Pages configuration or
deployment permissions. You can also redeploy from the workflow's **Run workflow**
button in the Actions tab.

## 🚀 Get Started

### Step 1: Deploy Your Site

**Option A: Launch in browser** (fastest — no install needed)

> [!TIP]
> Deploy a live site in 60 seconds — no software to install:
> [**Deploy Academic CV free**](https://hugoblox.com/templates/academic-cv?utm_source=github&utm_medium=readme&utm_content=get_started)

**Option B: Use the CLI**

```bash
# Requires Hugo Extended & Node.js
npx hugoblox create site --template academic-cv
```

### Step 2: Customize With AI + Visual Editing

<table>
<tr>
<td width="50%">

**✨ Hugo Chat** — AI customization

Tell Hugo Chat what you want in plain English. It generates structured pages with the right front matter, shortcodes, and blocks for this template.

> *"Add a publications page with my 2024 papers from this BibTeX file"*

[**Try Hugo Chat — free**](https://hugo.chat/?utm_source=github&utm_medium=readme&utm_content=step2_academic-cv)

</td>
<td width="50%">

**Ownable CMS** — visual editing in VS Code

1. Install [Ownable CMS](https://marketplace.visualstudio.com/items?itemName=ownable.ownable)
2. Open your project in VS Code
3. Click the Ownable icon to start editing visually

</td>
</tr>
</table>

![Ownable CMS in Action](https://raw.githubusercontent.com/HugoBlox/kit/main/.github/media/studio/slide-1.webp)
*Ownable CMS: Drag-and-drop page builder inside VS Code.*

> [!NOTE]
> **New to Hugo?** No problem. You don't need to know Hugo — edit visually or write Markdown. Hugo is the engine under the hood that makes your site fast, secure, and free to host. [Learn more →](https://docs.ownable.dev/?utm_source=github&utm_medium=readme&utm_content=docs_academic-cv)

---

## 💎 Go Premium

Love the free version? **Academic CV Pro** and **Resume Pro** take it further:

- Premium designs that make an unforgettable first impression
- Advanced timeline and layout options
- Full-featured course/lecture sections
- Remove attribution, priority support

| | **Academic CV** (Free) | **Academic CV Pro** |
| :--- | :---: | :---: |
| Design | Professional & clean | **Premium designs** |
| Layouts | Standard sections | **Advanced timelines** |
| Courses/lectures | Basic | **Full-featured** |
| Support | Community | **Priority** |

<p align="center">
  <a href="https://hugoblox.com/pricing?utm_source=github&utm_medium=readme&utm_content=premium_academic-cv"><b>Compare plans</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://hugoblox.com/templates/academic-cv-pro?utm_source=github&utm_medium=readme&utm_content=premium_deploy_academic-cv"><b>Deploy Academic CV Pro</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://hugoblox.com/templates/resume-pro?utm_source=github&utm_medium=readme&utm_content=premium_deploy_resume"><b>Deploy Resume Pro</b></a>
</p>

---

## 🏆 Why HugoBlox?

> *Why not just use WordPress, Webflow, or an AI builder like Lovable?*

| | **AI builders** (Lovable, v0) | **CMS platforms** (WordPress, Webflow) | **HugoBlox** |
| :--- | :---: | :---: | :---: |
| AI generates your pages | Yes | No | **Yes** |
| You own the output as readable files | No — React code | No — database | **Yes — Markdown** |
| Free to host forever | No | No | **Yes** |
| Human-editable without the tool | Barely | No | **Yes — it's Markdown** |
| Open source | No | No | **Yes — MIT licensed** |

> [!IMPORTANT]
> Your content is plain Markdown files. No lock-in, no database, no vendor dependency. If you ever want to leave, take your files and go.

---

## FAQ

<details>
<summary><b>Do I need to know Hugo?</b></summary>
No. Edit visually with Ownable CMS or write Markdown. Hugo is the build engine — you don't need to touch it.
</details>

<details>
<summary><b>Can I import my existing publications?</b></summary>
Yes. Drop a BibTeX file and publication pages are generated automatically with proper citations, metadata, and links.
</details>

<details>
<summary><b>Can I host for free?</b></summary>
Yes. GitHub Pages, Netlify, Vercel, and Cloudflare Pages all have free tiers for static sites.
</details>

<details>
<summary><b>Can I migrate my content later?</b></summary>
Yes. Your site is just Markdown files in a folder. Copy them anywhere.
</details>

<details>
<summary><b>What's Hugo Chat?</b></summary>
An AI assistant trained on Hugo and HugoBlox docs. Describe what you want and it generates the right pages with correct front matter. <a href="https://hugo.chat/?utm_source=github&utm_medium=readme&utm_content=faq_academic-cv">Free to try.</a>
</details>

<details>
<summary><b>Can I cancel Pro anytime?</b></summary>
Yes. No questions asked.
</details>

---

<h2 align="center">🚀 Ready to launch?</h2>

<p align="center">
  Deploy in 60 seconds. Customize with AI. Own it as Markdown forever.
</p>

<p align="center">
  <a href="https://hugoblox.com/templates/academic-cv?utm_source=github&utm_medium=readme&utm_content=cta_final"><b>Deploy Academic CV — free</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="https://hugo.chat/?utm_source=github&utm_medium=readme&utm_content=cta_final_academic-cv"><b>Customize with AI</b></a>
</p>

---

## Community & Support

- 💬 [**Discord**](https://discord.gg/z8wNYzb) — ask questions, share your site
- 📚 [**Docs**](https://docs.ownable.dev/?utm_source=github&utm_medium=readme&utm_content=community_academic-cv)
- ⭐ [**Star HugoBlox**](https://github.com/HugoBlox/kit) — help others find it
- 🐦 [**Follow on X**](https://x.com/GoOwnable)

### Sponsors

[**❤️ Sponsor on GitHub**](https://github.com/sponsors/gcushen) | [**🏢 Become a Partner**](https://github.com/sponsors/gcushen)

---

Copyright 2016-present [**Lore Labs**](https://lore.tech/?utm_source=github&utm_medium=readme).
Released under the [MIT License](./LICENSE.md).

<p align="center">
  <sub>HugoBlox is a trademark of Lore Labs.</sub>
</p>

<!--START_SECTION:news-->
<!--Updated at 2026-10-25T02:12:13.920Z-->
<!--END_SECTION:news-->
