# Design System — LUMÉ Atelier

## 1. Art direction

**Contemporary Classic:** cinematic architecture photography, strong but quiet composition, refined serif headlines, restrained sans-serif interface text, warm stone neutrals, charcoal surfaces, and fine divider lines.

## 2. Color tokens

| Token | Value | Intended use |
|---|---|---|
| `--color-ink` | `#171715` | Deep background and primary text |
| `--color-paper` | `#f4f1eb` | Main page background |
| `--color-paper-deep` | `#e9e3d9` | Alternate light section |
| `--color-white` | `#fbfaf7` | Text on dark surfaces |
| `--color-muted` | `#77736c` | Secondary text |
| `--color-accent` | `#b69a77` | Muted bronze accent |

## 3. Typography

- Display: Cormorant Garamond, with Georgia fallback.
- Interface/body: DM Sans, with Arial fallback.
- Headlines use compact line-height and negative tracking.
- Body copy uses a comfortable line-height and controlled measure.
- External fonts are optional enhancements; fallback stacks preserve the layout if the font provider is unavailable.

## 4. Layout

- Max content width: `88rem`.
- Fluid gutters: `clamp(1.25rem, 4vw, 4.5rem)`.
- Section spacing: `clamp(5rem, 10vw, 9.5rem)`.
- CSS Grid handles multi-column composition and the asymmetrical project gallery.
- Flexbox handles navigation, metadata, and compact horizontal groups.

## 5. Components

- Brand wordmark
- Desktop navigation
- Native details/summary mobile navigation
- Rounded CTA
- Full-bleed hero with image and layered gradients
- Project cards with image overlays
- Numbered service rows
- Process steps
- Editorial testimonial panel
- Contact link and footer

## 6. Interaction principles

- Hover effects are subtle and never required to understand an action.
- All interactive links retain visible focus styles.
- Native anchor navigation is used instead of simulated buttons.
- `prefers-reduced-motion` reduces animated transitions and smooth scrolling.
- No faux submit buttons or non-functional form fields are presented.

## 7. Responsive strategy

- Base styles establish the primary page composition; max-width media queries adapt it for narrower viewports.
- At `48rem`, grids and content stacks adapt to a single-column mobile composition.
- At `65rem`, desktop navigation is replaced with a native disclosure menu.
- At `78rem`, desktop navigation spacing tightens to prevent wrapping.
- At `25rem`, project and process grids become single-column layouts.

These are layout thresholds, not device labels. Re-test around the thresholds after content or font changes.
