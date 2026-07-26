# AFGJI — Air Force Golden Jubilee Institute

Official website for the **Air Force Golden Jubilee Institute (AFGJI)**, Subroto Park, New Delhi — India's first inclusive school. A production-grade institutional web presence designed and delivered by [Yashveer Labs](https://github.com/yashveersingh-dev).

---

## About the Institution

Founded in **1982** under the Indian Air Force Educational and Cultural Society, AFGJI was conceived as a pioneering experiment: bringing differently-abled children into the same classrooms as their peers, not as a concession, but as a structural commitment. It became **Asia's first inclusive school**.

Today, the institution serves **2,200+ students** across three wings — Primary, Senior, and a dedicated Special Wing — on a 7.9-acre campus in New Delhi, affiliated to the Central Board of Secondary Education (CBSE).

This website is the institution's primary public-facing presence: a source of information for prospective families, a portal for current students and parents, and a digital record of AFGJI's legacy.

---

## Features

**Navigation & Structure**
- Multi-level dropdown navigation for desktop (with nested sub-dropdowns)
- Full-screen mobile overlay navigation with accordion-style section expansion
- Sticky header with scroll-aware compression and backdrop blur
- Scrolling announcement ticker for live notices

**Homepage Sections**
- Full-viewport hero section with parallax background, animated headline, and a trust bar
- Institution overview with image, prose, and a glassmorphism quote block
- Animated statistics (counter scroll triggers via Intersection Observer)
- 3D flip-card grid explaining the school's key differentiators
- Horizontal scroll carousel for achievements and topper profiles
- Masonry photo gallery of campus life
- Admission categories panel (AF, NAF, Special Wing)
- Principal's message alongside an embedded virtual tour teaser
- News feed and downloadable circulars panel

**Design & UX**
- Custom CSS design system with `--navy`, `--gold`, and `--ivory` tokens
- Glassmorphism utilities (`glass`, `glass-navy`) for layered depth
- Shimmer animation on gold accent elements
- Smooth scroll progress bar at the top of the viewport
- Back-to-top button with animated entrance
- Custom gold scrollbar styling
- `Escape` key closes the mobile nav overlay

---

## Tech Stack

| Concern | Technology |
|---|---|
| Markup | HTML5 (semantic, single-file) |
| Styling | Tailwind CSS v3 via CDN |
| Icons | Iconify (Solar icon set) |
| Fonts | Inter — Google Fonts |
| Images | Unsplash (stock) + Supabase Storage (institutional) |
| Hosting | Static — any CDN or web server |
| Build | None required |

The site is intentionally dependency-free at the project level. There is no `package.json`, no bundler, and no framework runtime. The entire application ships as a single `.html` file.

---

## Architecture

```
afgji-website/
└── index.html          # Complete site — HTML, CSS, and JavaScript in one file
```

The site follows a **monolithic HTML pattern** appropriate for institutional landing pages where:
- Deployment must be straightforward (upload-and-serve)
- Maintenance is done by a small team without a development pipeline
- The page count is small and content changes are infrequent

Additional pages (e.g., `our-school.html`, `syllabus.html`, `contact.html`) referenced in the navigation are assumed to exist in the same deployment directory and are not part of this repository's scope.

**JavaScript modules within the file:**

| Module | Purpose |
|---|---|
| Scroll listener | Updates progress bar, navbar compression, back-to-top visibility |
| Mobile overlay | Open/close/escape handling for full-screen nav |
| Accordion logic | Single-open accordion for mobile nav sections |
| Counter observer | Intersection Observer triggers animated number counting |

---

## Why This Exists

AFGJI did not have a web presence that matched the institution's standing. The site needed to:

1. Be accessible to parents with varying levels of technical literacy
2. Work reliably on mid-range Android devices common in the demographic
3. Carry institutional weight through visual restraint — not flashy, but precise
4. Ship without a maintenance burden on the school's administrative staff

The design is intentionally conservative: navy and gold reflect the Air Force lineage; Inter provides legibility at small sizes; glassmorphism is used structurally rather than decoratively.

---

## Getting Started

No build step is required. To run locally:

**Option 1 — Any static server**
```bash
# Python (built into macOS/Linux, available on Windows via python.org)
python -m http.server 8080
# then open http://localhost:8080
```

**Option 2 — Node (if installed)**
```bash
npx serve .
```

**Option 3 — VS Code**
Open `index.html` with the **Live Server** extension.

> The page fetches Tailwind CSS, Inter, and Iconify from CDNs at runtime. An internet connection is required for full rendering during development.

---

## Deployment

The site deploys as a static file to any web host. Recommended options:

| Platform | Command / Steps |
|---|---|
| **Vercel** | `vercel --prod` or drag-and-drop folder in dashboard |
| **Netlify** | Drop folder into Netlify's deployment UI |
| **GitHub Pages** | Push to `gh-pages` branch; Pages will serve `index.html` |
| **Nginx / Apache** | Copy `index.html` to document root |

No environment variables, no server runtime, no database.

---

## Roadmap

The items below represent the planned evolution of this project:

- **Multi-page expansion** — Individual pages for each navigation link currently rendered as stubs (`our-school.html`, `syllabus.html`, etc.)
- **CMS integration** — Connect news, circulars, and event data to a headless CMS (likely Sanity or a Supabase table) to enable staff-level content updates without code changes
- **Admission portal** — A functional multi-step registration form with form validation and email confirmation
- **i18n** — Hindi-language toggle for broader parent accessibility
- **Progressive Web App** — Service worker + manifest for offline access to key documents (datesheets, circulars)
- **Performance audit** — Replace CDN-sourced Tailwind with a purged, production build to reduce CSS payload from ~30 kB to under 5 kB
- **Accessibility audit** — WCAG 2.1 AA compliance pass, particularly relevant given the institution's inclusive mandate

---

## Author

**Yashveer Singh**
Founder, [Yashveer Labs](https://github.com/yashveersingh-dev)

Yashveer builds software with an emphasis on precision and long-term maintainability. This project is part of a broader body of work delivering production-grade web systems for institutions and organizations that lack in-house engineering capacity.

---

## Credits

- **AFGJI Administration** — institutional content, imagery, and direction
- **[Unsplash](https://unsplash.com)** — stock photography used in the prototype
- **[Iconify / Solar](https://iconify.design)** — icon set
- **[Google Fonts — Inter](https://fonts.google.com/specimen/Inter)** — typeface
- **[Tailwind CSS](https://tailwindcss.com)** — utility-first CSS framework
- **[Supabase Storage](https://supabase.com)** — institutional image hosting

---

## License

MIT License — see [LICENSE](LICENSE) for full terms.

This license applies to the source code of this repository. Institutional branding, photography, and content remain the property of the Air Force Golden Jubilee Institute and the Indian Air Force Educational and Cultural Society.