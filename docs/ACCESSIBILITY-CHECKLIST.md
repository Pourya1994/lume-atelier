# Accessibility Checklist — LUMÉ Atelier

Target: use WCAG 2.2 AA as the evaluation goal. This checklist is not a certification.

## Structure and semantics

- [x] Document language and text direction are declared.
- [x] A skip link is provided.
- [x] Main content is wrapped in `<main>`.
- [x] Navigation landmarks have accessible labels.
- [x] Section headings describe their content.
- [x] One primary page heading is present.

## Images and media

- [x] Content images have descriptive alternative text.
- [x] Intrinsic width and height attributes are provided.
- [x] Decorative gradient layers are hidden from assistive technology.
- [ ] Review each final crop and alternative text after local images are selected.

## Keyboard and interaction

- [x] Navigation uses native anchors and a native details disclosure.
- [x] Focus indicators are visible through `:focus-visible`.
- [x] Links have meaningful names and destinations.
- [x] External links opened in a new tab use `noopener noreferrer`.
- [x] Reduced-motion preference is respected.
- [ ] Manually test keyboard navigation in target browsers.
- [ ] Verify disclosure-menu behavior with at least one screen reader.

## Visual presentation

- [ ] Measure text and UI contrast in a contrast checker after final image overlays are approved.
- [ ] Test at 200% zoom and narrow viewport widths.
- [ ] Confirm no text is clipped or obscured by fixed/sticky UI.
- [ ] Confirm tap targets are comfortably sized on touch devices.

## Important note

Automated checks cannot establish full accessibility. A manual keyboard, screen-reader, zoom, and contrast review is still required.
