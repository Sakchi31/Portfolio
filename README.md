# Sakchi Mandal – Portfolio

A static portfolio website (plain HTML, CSS and JavaScript). No build step.

## Structure
```
sakchi-portfolio/
├── index.html      # the whole site (HTML + CSS + JS)
├── assets/
│   └── sakchi.jpg  # profile photo
├── package.json    # optional, for the local dev command
├── vercel.json
├── .gitignore
└── README.md
```
Fonts (Bricolage Grotesque, Instrument Sans, JetBrains Mono) load from Google Fonts.

## Run locally
- Easiest: double-click `index.html`.
- Or with a local server: `npm run dev` (needs Node.js) or `python -m http.server 3000`, then open http://localhost:3000

## Deploy
Push to GitHub, then import the repo in Vercel (Framework Preset: Other, no build command, output directory blank).
