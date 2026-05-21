# Andrés Ruiz — eLearning & UX Designer Portfolio

A personal portfolio website for Andrés Ruiz, a Graphic Designer specializing in eLearning, UI/UX, and LMS administration with 10+ years of experience.

## Technologies

- Pure HTML, CSS, and JavaScript — no build step or framework required
- Hosted as a static site on Netlify
- Google Fonts (DM Serif Display + DM Sans) loaded via CDN

## Features

- Filterable portfolio grid (Web Design/UX-UI, Video Creation, eLearning, Graphic Design)
- Lightbox viewer supporting images, videos, iframes (eLearning), PDFs, and multi-image galleries
- Responsive layout with mobile breakpoints
- Smooth scroll navigation with fixed header
- Skills grid and experience timeline
- Contact section and CV download link

## Running locally

Since the site is a single HTML file with no build process, you can open `index.html` directly in a browser or serve it with any static file server:

```bash
npx serve .
# then visit http://localhost:3000
```

Or use the Netlify CLI for a full local preview (including Netlify headers):

```bash
netlify dev
```

## Project assets

Portfolio project assets (images, videos, eLearning HTML packages, CV PDF) are referenced via relative paths:

- `projects/web-design/…`
- `projects/video/…`
- `projects/elearning/…`
- `projects/graphic-design/…`
- `cv/andresRuiz-CV-2026-EN.pdf`

These must be uploaded alongside `index.html` for the portfolio cards and lightbox to display correctly.
