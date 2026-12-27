# Frontend Architecture — LUMÉ Atelier

## 1. Constraints

- HTML5 and CSS3 only.
- No JavaScript, frameworks, component libraries, or runtime dependencies.
- One HTML document and one authored stylesheet.

## 2. Document structure

```text
body
├── skip-link
└── main#main-content
    ├── section.hero#home
    │   ├── img.hero__image
    │   ├── div.hero__scrim
    │   ├── header.site-header
    │   ├── hero counter
    │   ├── hero content
    │   └── hero values / project anchor
    ├── section.studio-section#studio
    ├── section.projects-section#projects
    ├── section.services-section#services
    ├── section.process-section#process
    ├── section.testimonial-section#testimonials
    └── section.contact-section#contact
└── footer.site-footer
```

## 3. CSS organization

`styles.css` is ordered by concern:

1. Design tokens
2. Reset and base styles
3. Shared typography and links
4. Hero and header
5. Studio introduction
6. Selected projects
7. Services
8. Process
9. Testimonial
10. Contact
11. Footer
12. Responsive layout
13. Motion preferences

## 4. Naming convention

BEM-inspired names are used:

- Block: `.project-card`
- Element: `.project-card__image`
- Modifier: `.project-card--large`

Classes are named for purpose rather than current visual appearance. Avoid adding selectors that depend on deep DOM nesting.

## 5. Layout decisions

- CSS Grid is used for the studio split, asymmetric project gallery, process steps, and contact layout.
- Flexbox is used for header alignment, project metadata, footer rows, and hero bottom controls.
- Logical properties such as `padding-inline`, `inset-block`, and `margin-block` reduce direction-specific assumptions.
- `minmax(0, 1fr)` prevents long content from forcing grid tracks wider than their available space.
- Images use explicit dimensions and `object-fit` to reduce layout shift and maintain deliberate crops.

## 6. Interaction decisions

- Mobile navigation uses native `<details>` and `<summary>`; no script is needed.
- Page navigation uses anchor links.
- External links use `rel="noopener noreferrer"` when opening a new tab.
- The hero counter is static and is not presented as an operating carousel.
- Contact initiation uses a mailto link; no form data is collected or stored.

## 7. Security boundary

The page is a static presentation layer. It does not process user input, authenticate users, store data, or invoke a backend. This limits application-level attack surface but does not mean the deployment is "fully secure". Hosting configuration, HTTPS, headers, dependency governance, and third-party asset privacy must be assessed separately.

## 8. Asset strategy

The current prototype hotlinks image files from Pexels to make source and license information traceable. For a stable portfolio release, copy the approved files into `assets/images/`, use local relative paths, retain the asset credits, and review the current license terms before publication.
