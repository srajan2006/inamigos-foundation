# 🤝 InAmigos Foundation — NGO Awareness Website

A responsive, single-page awareness and outreach website for **InAmigos Foundation**,
a Section 8, 80G & 12A certified non-profit headquartered in Bilaspur, Chhattisgarh,
working across 28 states of India. Built with **plain HTML5, CSS3 and vanilla
JavaScript** — no frameworks, no build step, no dependencies to install.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![No Framework](https://img.shields.io/badge/Framework-None-2EA44F)
![Responsive](https://img.shields.io/badge/Responsive-Yes-2EA44F)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

- [About the Project](#-about-the-project)
- [Preview](#-preview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Deployment](#-deployment)
- [Customization Guide](#-customization-guide)
- [Data Sources & Disclaimers](#-data-sources--disclaimers)
- [Contributing](#-contributing)
- [License](#-license)
- [Contact](#-contact)

---

## 📖 About the Project

This site exists to give **InAmigos Foundation (IAF)** a clean, modern, mobile-friendly
landing page that does three jobs at once:

1. **Builds trust** — surfaces the Foundation's real registrations (Section 8, 80G &
   12A, CSR-1, NGO Darpan, ISO 9001:2015) and honors up front.
2. **Tells the story** — explains its six flagship initiatives (SEVA, Bachpanshala,
   Jeev, Udaan, Prakriti, Vikas) in plain language with real objectives, beneficiaries
   and impact figures.
3. **Drives action** — gets visitors to volunteer, donate, apply for an internship, or
   get in touch, with one click.

All copy is based on publicly available information from the Foundation's official
website, About Us page, Internshala listings, and public social profiles — see
[Data Sources & Disclaimers](#-data-sources--disclaimers) for the full breakdown and
a few things to verify before this goes live.

## 🖼️ Preview

> Add a screenshot once the site is deployed or opened locally, then drop it in
> as `preview.png` at the repo root and uncomment the line below:
>
> ```md
> ![InAmigos Foundation website preview](./preview.png)
> ```

## ✨ Features

- 🎯 Hero section with real org-wide impact stats and two primary CTAs
- 🔢 Animated, scroll-triggered counters for all impact figures
- 🗂️ Six project cards (SEVA, Bachpanshala, Jeev, Udaan, Prakriti, Vikas) with
  objective / beneficiaries / impact for each
- 🏅 Certification "seal" badges (Section 8, 80G & 12A, CSR-1, NGO Darpan, ISO
  9001:2015) plus a Honors & Milestones list
- 🖼️ Lightbox photo gallery (keyboard- and screen-reader-accessible)
- 📱 Fully responsive — mobile, tablet and desktop breakpoints
- 🎬 Scroll-reveal animations via `IntersectionObserver`, with `prefers-reduced-motion`
  respected
- ♿ Accessibility basics built in: skip-to-content link, visible focus states,
  semantic landmarks, descriptive `alt` text
- 🧩 Zero dependencies — no npm install, no build tools, no frameworks

## 🛠️ Tech Stack

| Layer       | Choice                                                              |
|-------------|----------------------------------------------------------------------|
| Markup      | Semantic HTML5                                                      |
| Styling     | CSS3 — custom properties, Flexbox & Grid, no preprocessor needed    |
| Behavior    | Vanilla JavaScript (ES6) — no jQuery, no framework                  |
| Icons       | [Font Awesome 6](https://fontawesome.com/) (Free, via CDN)           |
| Fonts       | [Fraunces](https://fonts.google.com/specimen/Fraunces), [Work Sans](https://fonts.google.com/specimen/Work+Sans), [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) (Google Fonts, via CDN) |

## 📁 Project Structure

```
inamigos-foundation/
├── index.html        # All page content & structure (semantic HTML5)
├── css/
│   └── style.css      # Design tokens, layout, responsive styles, animations
├── js/
│   └── script.js       # Mobile nav, scroll-reveal, counters, lightbox
└── README.md           # This file
```

## 🚀 Getting Started

No installs, no build step — it's static HTML/CSS/JS.

### Option A — Just open it

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

Double-click `index.html`, or open it from your browser's `File → Open` menu.

### Option B — Serve it locally (recommended)

Running it through a tiny local server avoids any browser quirks with `file://`
paths and mirrors how it'll behave once deployed.

```bash
# Python 3 (most systems already have this)
python3 -m http.server 8000
# → open http://localhost:8000

# OR, in VS Code: install the "Live Server" extension,
# then right-click index.html → "Open with Live Server"
```

## 🌐 Deployment

This is a static site, so any of the following work — all free:

### GitHub Pages
1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`.
4. Choose the `main` branch and `/ (root)` folder → **Save**.
5. Your site will be live at `https://<your-username>.github.io/<your-repo>/`.

### Netlify / Vercel
Drag and drop the project folder onto the Netlify or Vercel dashboard, or connect
the GitHub repo directly for automatic deploys on every push.

### Cloudflare Pages
Connect the repo (or upload the folder) in the Cloudflare Pages dashboard — no
build command is needed since there's nothing to compile.

## 🎨 Customization Guide

| Want to change...        | Edit this                                                            |
|---------------------------|------------------------------------------------------------------------|
| Colors & fonts            | CSS custom properties under `:root` at the top of `css/style.css`    |
| Impact numbers / counters | `data-count` and `data-suffix` attributes in `index.html` — the JS animates to whatever number you set |
| Gallery photos            | Each `.gallery-item` button's `<img src>` and `data-caption` attribute |
| Project accent colors     | The six `--acc-*` variables in `css/style.css`                       |
| Nav links / sections      | `<ul class="nav-menu">` in `index.html`                              |

## 📌 Data Sources & Disclaimers

Content was compiled from InAmigos Foundation's official website
(`inamigosfoundation.org.in`), its About Us page, its Internshala listings, and its
public Instagram, X/Twitter and LinkedIn profiles. A few things to check before
treating this as production-ready:

1. **Hotlinked images.** The gallery, hero background and logo currently load
   directly from `inamigosfoundation.org.in`. That keeps things authentic for now,
   but it's fragile — if that server changes its file structure or blocks
   hotlinking, images will break. For production, download them into a local
   `/assets` folder and update the `src` paths.
2. **Awards & honors.** The "Top 5 Best NGOs of the Year 2025" (Mayor of Delhi),
   "SPJIMR SICA 2025 Finalist," the Rajya Sabha MP recognition, and the
   "100,000+ interns / 5+ year Internshala partner" figures were supplied as known
   facts about the organization. They could not be independently confirmed through
   public search — verify with the Foundation's team and link a source/certificate
   if one exists.
3. **Testimonials.** Clearly labeled as sample/illustrative — replace with real,
   permission-cleared quotes from named volunteers or interns when available.
4. **Live third-party links** (recheck periodically, as they can expire or change):
   - Volunteer sign-up → Google Form (`forms.gle/AB4c1hLaDDmtrKGU7`)
   - Donate → Razorpay payment page (`rzp.io/l/kWQ87HP`)
   - Internships → Foundation's live Internshala listing page

## 🤝 Contributing

Contributions, fixes and content updates are welcome:

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add: your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

## 📄 License

This project is provided under the **MIT License** — feel free to adapt it for the
Foundation's own use. Swap in a different license (or remove this section) if the
Foundation prefers otherwise.

## 📬 Contact

**InAmigos Foundation**
Ward No. 5, Gram Post, Sipat Ujwal Nagar, Bilaspur, Chhattisgarh – 495555, India

- 📧 [support@inamigosfoundation.org.in](mailto:support@inamigosfoundation.org.in)
- 🌐 [inamigosfoundation.org.in](https://inamigosfoundation.org.in/)
- 📘 [Facebook](https://www.facebook.com/share/1CeyCkB3uL/) · 📸 [Instagram](https://instagram.com/inamigos) · ✖️ [X/Twitter](https://twitter.com/InamigosF) · 💼 [LinkedIn](https://www.linkedin.com/company/inamigos-foundation) · ▶️ [YouTube](https://youtube.com/@inamigosfoundation)

---

<p align="center"><sub>Built to help InAmigos Foundation reach more volunteers, donors and interns — #BecomeAnAmigo</sub></p>
