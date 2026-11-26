# MD. Rafshan Jony — Portfolio

A modern, animated single-page portfolio for **MD. Rafshan Jony**, Sales Operations professional with 6+ years of FMCG experience.

## Features

- Dark / light mode (persisted, no flash on load)
- Animated gradient hero with floating blobs & particles
- Typing role text + animated counters
- Scroll-reveal animations
- Responsive (mobile / tablet / desktop)
- Print-friendly
- Open Graph / Twitter share preview

## Tech Stack

- HTML5
- Tailwind CSS 3 (pre-built to `styles.css`)
- Vanilla JavaScript
- Lucide Icons (pinned CDN version)

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | The whole page |
| `styles.css` | Built Tailwind CSS (commit this file) |
| `input.css`, `tailwind.config.js` | Tailwind source / config |
| `og-image.jpg` | 1200×630 social share preview |
| `Rafshan_Jony_CV.pdf`, `Rafshan_Photo.jpg` | Assets |

## Editing styles

If you add or change Tailwind classes in `index.html`, rebuild the CSS:

```bash
npm install
npm run build:css
```

Then commit the updated `styles.css`.

## Deploy

Hosted on Vercel (static site, no build step needed — `styles.css` is already built).
Import the repo at [vercel.com/new](https://vercel.com/new) and deploy.

## Contact

- Email: rafshan0jony@gmail.com
- LinkedIn: https://www.linkedin.com/in/rafshan-jony-2a1a6111a/
