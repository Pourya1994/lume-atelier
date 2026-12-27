# LUMÉ Atelier

**Contemporary Classic — Architecture & Interior Design Portfolio**

A responsive, one-page portfolio concept built with **HTML5 and CSS3 only**. The approved visual direction is the Contemporary Classic concept: cinematic full-bleed architecture photography, a transparent overlay header, refined serif display typography, warm neutrals, dark editorial sections, and asymmetrical project layouts.

> This is a fictional portfolio concept. Studio details, project names, project locations, statistics, and the sample testimonial are illustrative content, not claims about a real architecture practice or clients. Replace them with verified information before presenting the website as a real business website.

## Technology

- Semantic HTML5
- CSS3 (custom properties, Grid, Flexbox, logical properties, responsive media queries)
- BEM-inspired class naming
- Native HTML `<details>` disclosure for the mobile navigation
- No JavaScript
- No UI framework or CSS library

## Run locally

Open `index.html` in a browser. For local development, a static server is recommended (for example, VS Code Live Server). No build step or package installation is required.

## Project structure

```text
LUME-Atelier/
├── .vscode/
│   └── settings.json
├── assets/
│   └── images/
│       └── .gitkeep
├── docs/
│   ├── ACCESSIBILITY-CHECKLIST.md
│   ├── ARCHITECTURE.md
│   ├── ASSET-CREDITS.md
│   ├── DESIGN-SYSTEM.md
│   ├── PROJECT-BRIEF.md
│   └── TEST-PLAN.md
├── index.html
├── styles.css
├── README.md
└── START-HERE-FA.txt
```

## Image handling

The current version loads its photography from Pexels URLs; image files are not bundled in `assets/images/`. This keeps the static prototype lightweight but means the images require an internet connection. The selected sources and creators are documented in [`docs/ASSET-CREDITS.md`](docs/ASSET-CREDITS.md). Review the source pages and current license terms before redistribution or reuse.
Typography is loaded from Google Fonts (Cormorant Garamond and DM Sans); local fallback font stacks are defined in `styles.css`. The font files are not bundled with this repository.

## Contact details

The `.example` email address is intentionally reserved and non-deliverable. Replace it, along with the conceptual studio location and generic social links, before public deployment.

## Quality status

- [x] Semantic page structure and single primary heading
- [x] Responsive layouts with documented breakpoints
- [x] CSS-only mobile navigation
- [x] Visible keyboard focus and skip link
- [x] Reduced-motion preference support
- [x] Image alternative text and dimensions
- [x] No custom JavaScript or form data collection
- [ ] Browser-based visual QA at target breakpoints
- [ ] Reconfirm image source terms and attribution before redistribution
- [ ] Complete browser-based HTML, visual, and manual accessibility checks

## Owner

Portfolio concept implementation by **Pourya Zandi**.
