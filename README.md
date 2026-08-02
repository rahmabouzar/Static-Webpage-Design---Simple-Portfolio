# Rahma Bouzar — Portfolio

A static portfolio site built for **Project 1: Static Webpage Design** of the
DecodeLabs Frontend Development Industrial Training Kit (Batch 2026).

🔗 Live structure: `index.html` + `style.css` (no build step, no frameworks)
 ![Home](images/screencapture-Static-Webpage-Design-Simple-Portfolio-index-html.png)

---

## Why this project

Project 1's brief was deliberately narrow: no JavaScript, no frameworks, no
"complex animations." Just HTML and CSS, judged on **semantic integrity** —
whether the markup describes the content correctly, and whether the styling
logic is clean enough to maintain.

I used it as an excuse to actually build the personal portfolio I'd been
putting off, instead of a throwaway practice page. So this isn't a generic
template with placeholder text — it's my real resume (experience, education,
certifications) turned into a webpage, with a hero photo I picked because its
color palette gave the whole site its theme.

## The process

**1. Information architecture before code.**
Before writing a single tag, I mapped the content into a sitemap: Hero → About
→ Skills → Experience → Education → Certifications → Contact. Each section
answers one question a recruiter would ask, in the order they'd ask it.

**2. Semantic HTML first, styling second.**
The page is built with `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`,
and `<footer>` — no `<div>` soup. There is exactly one `<h1>` on the page, and
heading levels never skip (`h1 → h2 → h3`), so the document outline makes
sense to both browsers and screen readers.

**3. Color palette extracted from the hero photo.**
Instead of picking colors by eye, I ran the avatar image through a color
extraction script (`colorthief`) to pull its dominant palette — a near-black
ink, a warm cream, a coral accent, and a dusty mauve — and turned those into
CSS custom properties (`:root` tokens) reused everywhere. One source of
truth, no repeated hex codes.

**4. Layout: Grid for structure, Flexbox for components.**
CSS Grid lays out the macro page (hero columns, card grids for Skills,
Experience, Education). Flexbox handles micro alignment inside components
(nav links, tag pills, contact list). This split is intentional — it's the
same distinction the training brief draws between "page structure" and
"component alignment."

**5. DRY styling, no ID selectors.**
All styling is done through reusable classes (`.skill-card`, `.project-card`,
`.education-card`, `.btn`) defined once in `style.css` and reused across
sections — never inline styles, never styling by `#id`.

**6. Assets as data, not afterthoughts.**
The hero image is converted to WebP and given explicit `width`/`height`
attributes so the browser reserves its space before it loads, avoiding
layout shift. It also has real, descriptive `alt` text.

**7. Accessibility as a requirement, not a nice-to-have.**
Visible focus states on every interactive element, sufficient color
contrast, `aria-label`s on landmark regions, and decorative SVG icons marked
`aria-hidden="true"` so they don't clutter screen-reader output.

**8. Quality gate before shipping.**
Before calling it done, the markup was checked against the brief's own
checklist: one `<h1>`, semantic landmarks, external CSS only, Grid/Flexbox
used correctly, images with explicit dimensions, and a pass through
W3C-style structural validation.

## Stack

- HTML5 (semantic markup)
- CSS3 (custom properties, Grid, Flexbox, no preprocessor)
- Google Fonts: Space Mono (headings/labels), Inter (body)
- Zero JavaScript, zero dependencies

## File structure

```
portfolio/
├── index.html
├── style.css
├── images/
│   └── avatar.webp
└── README.md
```

## Author

**Rahma Bouzar** — MSc Student, Information Systems & Data (USTO-MB) ·
Frontend Developer
📧 rahmabouzar2004@gmail.com · [LinkedIn](https://www.linkedin.com/in/rahmabouzar-8b5001325) · [GitHub](https://github.com/rahmabouzar)
