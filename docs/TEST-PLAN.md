# Test Plan — LUMÉ Atelier

## 1. Viewport matrix

| Class | Widths to test | Expected result |
|---|---:|---|
| Small mobile | 320, 360 px | Single-column content, no horizontal scroll |
| Mobile | 390, 430 px | Readable hero and mobile menu; project grid is single-column at 390px and two-column at 430px |
| Tablet | 768, 900 px | Mobile disclosure menu remains usable; content grids do not collide |
| Laptop | 1024, 1280 px | Mobile menu at 1024px; desktop navigation at 1280px; hero matches the approved composition |
| Navigation boundary | 1040, 1041 px | Mobile menu at 1040px; desktop navigation above 1040px |
| Large desktop | 1440, 1728, 1920 px | Content remains capped and balanced; imagery does not distort |

## 2. Functional tests

- Activate every primary navigation anchor and confirm it reaches the matching section.
- Open and close the mobile navigation using pointer and keyboard.
- Follow the hero CTA to the project section.
- Follow each project card enquiry anchor to Contact.
- Confirm the email link opens the user's configured mail client with the intended subject.
- Confirm external social links open safely in a new tab.

## 3. Visual tests

- Check hero photograph fills the complete hero background, including the header region.
- Confirm header remains transparent and sits above the image.
- Confirm title, paragraph, CTA, counter, and lower values strip match the reference hierarchy.
- Check image crops and focal points at mobile, tablet, and desktop breakpoints.
- Check all section transitions, divider alignment, and whitespace rhythm.

## 4. Accessibility tests

- Navigate the full page using Tab and Shift+Tab.
- Confirm skip link appears on focus and moves focus to main content.
- Check focus visibility on every link and disclosure control.
- Test browser zoom at 200%.
- Test with reduced motion enabled.
- Run a screen-reader spot check for landmarks, headings, link names, and mobile menu.
- Verify contrast for text on the hero image after final image selection.

## 5. Technical checks

- Validate HTML with the W3C Nu HTML Checker.
- Inspect CSS syntax and unused rules.
- Check browser console for failed image/font requests.
- Check `document.documentElement.scrollWidth` against `document.documentElement.clientWidth` at each viewport.
- Run Lighthouse or equivalent for performance and accessibility signals.
- Confirm no JavaScript files are loaded and no form data is transmitted.

## 6. Exit criteria

Do not call the project release-ready until all blocking defects are resolved, images are localized or their external dependency is explicitly accepted, and browser-based visual and accessibility checks are documented.
