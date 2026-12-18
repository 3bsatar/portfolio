# Mahmoud Mesalem — QA Automation Engineer Portfolio

**Live site:** https://mahmoud-mesalem.vercel.app

Personal portfolio for a QA Automation Engineer based in Cairo, Egypt: experience timeline, real projects with case studies, certifications, skills and contact links.

## What's inside

- **Experience timeline** — Gantt-style view of every role, with a detail panel for each (what I did, tools, products tested).
- **Projects** — commercial products first (warehouse and fulfilment systems, travel booking, e-learning, mobile and web platforms), then training and practice projects with GitHub links. Each opens a case study.
- **Skills** — filterable by category, with search.
- **Certifications** — ISTQB Foundation, Agile Tester, Mobile Application Testing, Performance Testing, Testing with Generative AI and Advanced Test Automation Engineer, with a certification row on the experience timeline.
- **Interactive touches** — command palette (`Ctrl/⌘ + K`), a Playwright-style terminal demo with a "Break it" toggle, switchable accent colour, animated hero and scroll reveals.
- **Accessible and responsive** — keyboard navigation, reduced-motion support, mobile layout tested down to 375px.
- **SEO and sharing** — meta tags plus Open Graph / Twitter card image for link previews.

## Tech

Plain HTML, CSS and JavaScript in a single `index.html`. No framework and no build step. Content (jobs, projects, certifications, skills) lives in data arrays at the top of the script and the page renders from them, so adding an entry means adding one object.

```
.
├── index.html                  # the whole site
├── assets/                     # screenshots, logos, social preview image
└── Mahmoud-Mesalem-CV.pdf
```

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Hosted on Vercel as a static site:

```bash
vercel deploy --prod
```

## Contact

- LinkedIn: https://www.linkedin.com/in/mahmoud--mesalem
- GitHub: https://github.com/3bsatar
