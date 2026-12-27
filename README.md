<h1 align="center">Sullyvan TREMOR — Portfolio</h1>

<p align="center">
  Freelance Senior Software Engineer based in Toulouse, France.<br>
  Cloud on AWS, full stack TypeScript, software quality.
</p>

<p align="center">
  <a href="https://sullyvantremor.fr/en/"><b>Visit the site</b></a> ·
  <a href="https://calendly.com/tremor-sullyvan-pro">Book a meeting</a> ·
  <a href="https://www.linkedin.com/in/sullyvan-tremor">LinkedIn</a>
</p>

<p align="center">
  <a href="https://sullyvantremor.fr/en/"><img src="docs/preview.jpg" alt="Home page of the portfolio" width="900"></a>
</p>

This repository holds the source of my portfolio: who I am, what I can do for a client, the assignments I have worked on, and my CV.

## Highlights

- 🌍 **French and English**: one address per language (`/` and `/en/`), declared to search engines with `hreflang`, with a flag link between the two.
- 🌗 **Light and dark mode**: follows the device setting, with a toggle.
- 📱 **Responsive**: desktop, tablet and mobile.
- ♿ **Reduced motion**: the animated background and the logo carousel stop for visitors who ask for less motion.
- ✉️ **Contact without a server**: the form opens the visitor's mail app with a pre-filled message.

## Why a static site rather than a SPA?

The site is not a Single-Page Application: it is one hand-written page per language, sharing one stylesheet and one script, with no framework and no build step.

- **The need is small.** The content changes a few times a year. There are no routes, no data to fetch from a server and no user accounts, which are the problems a SPA framework is good at solving.
- **Nothing to maintain around it.** No packages to install, upgrade or patch. The files in this repository are the files that are served.
- **Light to load.** There is no framework runtime to download before the page works.
- **Simple hosting.** GitHub Pages serves the files as they are, so merging into `main` publishes the site.

The trade-off: the two pages are maintained by hand in parallel, and the expertise and experience lists need JavaScript to be displayed. If the site grew (several pages, a blog, a third language), I would move to a static site generator.

## Use of AI

I maintain this project with the help of [Claude Code](https://claude.com/claude-code). The AI drafts and applies changes, checks them in a headless browser and opens pull requests. I decide what goes in, confirm every fact about my experience and approve changes before they go live. Commits made with its help carry a `Co-Authored-By: Claude` line.

## Run it locally

Nothing to install:

```bash
git clone https://github.com/sully-tremor/portfolio.git
cd portfolio
python3 -m http.server 8000
# then open http://localhost:8000
```

Use the local server rather than opening the files directly, so that the language link works.

<details>
<summary><b>Maintenance notes</b></summary>

### Repository layout

```
.
├── index.html            # French page
├── en/index.html         # English page
├── favicon.ico           # Favicon at the default address
├── cv.pdf                # Downloadable CV (French)
├── cv-en.pdf             # Downloadable CV (English)
├── assets/               # Stylesheet, script and images
│   ├── site.css
│   ├── site.js           # Behaviour, assignments and expertise
│   ├── portrait.jpg
│   ├── logo.svg          # Logo and favicon
│   ├── favicon-96.png    # PNG favicon, for search engines
│   ├── apple-touch-icon.png
│   ├── badges/           # Certification badges
│   └── logos/            # Client logos for the carousel
├── docs/                 # Images used by this README
├── signature/            # Email signature images (do not move)
├── CNAME                 # Custom domain
├── sitemap.xml           # Pages listed for search engines
├── robots.txt
└── .nojekyll             # Serves the files as they are on GitHub Pages
```

`index.html`, `en/`, the two CVs, `signature/`, `CNAME` and `.nojekyll` stay at the root: their addresses are public or required by GitHub Pages.

### Updating the content

Page text is in `index.html` and `en/index.html`. Assignments and expertise are JavaScript arrays in `assets/site.js` (`xpFr` / `xpEn` and `skillsFr` / `skillsEn`). Every change has to be made in both languages.

### Email signature

The images in `signature/` are loaded by emails already sent, from `https://raw.githubusercontent.com/sully-tremor/portfolio/main/signature/<file>`. **Do not rename or delete them.**

</details>

---

© 2027 Sullyvan TREMOR
