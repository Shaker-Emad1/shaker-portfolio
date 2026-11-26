# Shaker Emad | Portfolio

Personal portfolio of **Shaker Emad**, Backend .NET Developer. A single static page in Arabic (RTL) with a dark, terminal-inspired look, built with plain HTML, CSS and JavaScript. No framework, no build step.

**Live preview:** https://shaker-portfolio-preview.pages.dev/

![Hero](docs/hero.png)

## Features

- **Animations:** animated loader, orbiting tech chips around the profile photo, typing role line, scroll reveals, animated skill bars and counters.
- **Skill Lab:** tabbed skills section (Backend, Frontend, Database, Architecture, Tools) with a radar chart that updates for the selected tab.
- **Project popups:** click a project card to open a detail popup with description, features, tech tags and a link to the live site.
- **Loader:** short boot-style loading screen on first visit.
- **Contact form:** sends messages by email through [FormSubmit](https://formsubmit.co), with a honeypot field against spam and a `mailto:` fallback if sending fails.
- **CV download:** one-click PDF download (`cv.pdf`).
- **Lite mode:** a header toggle that turns heavy effects off for slower devices.
- **Low layout shift:** measured CLS of about 0.04 in Chrome, below the 0.1 "good" threshold.
- Respects `prefers-reduced-motion`.

| Project popup | Skill Lab |
|---|---|
| ![Project popup](docs/popup.png) | ![Skill Lab](docs/lab.png) |

## Tech

HTML5, CSS3 (grid, custom properties, animations), vanilla JavaScript, SVG (radar chart), Google Fonts (Cairo, JetBrains Mono). Hosted on Cloudflare Pages.

## Run locally

```bash
git clone https://github.com/Shaker-Emad1/shaker-portfolio.git
cd shaker-portfolio
python3 -m http.server 8000
# open http://localhost:8000
```

Or open `index.html` directly. Fonts load from Google Fonts, so an internet connection is needed for the intended typography.

## Structure

```
index.html   the whole site (HTML, CSS, JS)
cv.pdf       CV download
photo.jpg    profile photo
img/         project screenshots
docs/        README screenshots
```

## Contact form note

The form posts to FormSubmit. The first submission triggers an activation email to the site owner; messages are delivered after it is activated.
