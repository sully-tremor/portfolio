# Portfolio — Sullyvan Tremor

Showcase site of **Sullyvan Tremor**, freelance Senior Software Engineer based in Toulouse, France.

🌐 **Live:** https://sullyvantremor.fr
📅 **Book a slot:** https://calendly.com/tremor-sullyvan-pro
💼 **LinkedIn:** https://www.linkedin.com/in/sullyvan-tremor

---

## Site content

A single page, organised in sections:

| Section | Content |
|---|---|
| Hero | Introduction, availability, Calendly and CV buttons |
| About | Profile, ways of working, key figures |
| What I can do for you | Expertise: cloud, development, software quality, AI |
| Experience | Assignments from 2020 to 2026, with the detail of each contribution |
| Certifications & education | AWS, Google Cloud, Master's and Bachelor's degrees |
| FAQ | Kinds of work, remote work, stack, short assignments, getting started |
| Contact | Calendly, CV, contact form, copy of the email address |
| Footer | "They've trusted me" logo carousel, LinkedIn and GitHub links |

### Features

- **French / English**: follows the browser language (French, otherwise English), with an FR/EN button (the choice is remembered). `?lang=en` or `?lang=fr` forces the language. English strings live in `index.html` (`EN`, `skillsEn`, `xpEn`).
- **Light / dark mode**: follows the device setting, with a toggle button (the choice is remembered).
- **Animated network** behind the hero, disabled when the visitor has enabled "reduce motion".
- **Client logo carousel**, scrolling continuously and pausing on hover.
- **Contact form**: opens the visitor's mail app with a pre-filled message (no server).
- **Responsive**: desktop, tablet and mobile.

## Repository layout

```
.
├── index.html            # The site (HTML, CSS and JS in a single file)
├── portrait.jpg          # Hero photo
├── cv.pdf                # Downloadable CV (French)
├── cv-en.pdf             # Downloadable CV (English)
├── badge-aws.png         # Certification badges
├── badge-gcp.png
├── logo-*.png            # Client logos for the carousel
├── CNAME                 # Custom domain
├── signature/            # Email signature images (see below)
└── .nojekyll             # Serves the files as they are on GitHub Pages
```

## Tech

- HTML, CSS and JavaScript with **no framework and no build step**.
- **Poppins** and **Inter** fonts (Google Fonts).
- Hosted on **GitHub Pages**, from the root of the `main` branch.

## Run locally

Nothing to install:

```bash
git clone https://github.com/sully-tremor/portfolio.git
cd portfolio
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` directly in the browser works too.

## Update the site

1. Edit `index.html` (or replace an image, the CV…).
2. Merge into `main`.
3. GitHub Pages republishes automatically within a minute or two.

Assignments and expertise are described in JavaScript arrays at the bottom of `index.html` (`xpFr` / `xpEn` and `skillsFr` / `skillsEn`): adding an assignment means adding an object to both `xp` arrays. Every change has to be made in both languages.

## Email signature

The `signature/` folder hosts the images used by the Gmail signature. They must stay publicly accessible: **do not rename or delete them**, otherwise images in emails already sent will stop showing.

| File | Use |
|---|---|
| `photo.jpg` | Round signature photo |
| `linkedin.png`, `github.png` | Social icons |
| `calendrier.png` | Icon of the booking button |
| `bandeau-anime.gif` | Current animated banner |
| `bandeau-v2.jpg`, `bandeau.jpg` | Old banners, kept for emails already sent |

The images are loaded from `https://raw.githubusercontent.com/sully-tremor/portfolio/main/signature/<file>`.

---

© 2027 Sullyvan Tremor
