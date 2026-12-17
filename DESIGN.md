# DeskPilot Landing Page Design Reference

## Sources

- Primary implementation/reference: attached `4066ba22-4f73-43d0-a389-5a6302b4c24c-deskpilot-landing.html`
- Comparative source: https://freefall.run
- Local implementation: `index.html`
- Preview: http://localhost:4173/

The Firecrawl CLI was unavailable in this environment, so no `.firecrawl/design-reference.json` or downloaded screenshot could be produced. The comparable live page was inspected through accessible page text. The attached HTML is the primary visual source and was treated as user-provided evidence.

## Observed Design Direction

- Warm neutral page background with a white surface and dark ink.
- Hero uses a large, rounded card with a blue-to-peach sky gradient.
- Orange/coral is the primary action and brand accent.
- Typography is native system sans-serif, with strong negative letter spacing in headings.
- Layout is spacious and desktop-first, with a 1120px content container and 84px section padding.
- Cards use 16-22px radii, 1px warm neutral borders, and restrained shadow.
- Main sections include hero, trust strip, process steps, operating modes, companion states, use cases, safety, MCP, comparison, install, FAQ, and CTA.
- Imagery is mostly product-mockup driven, with inline SVG marks and abstract Windows UI illustrations.

## Extracted Tokens

| Role | Value |
|---|---|
| Background | `#fbfaf8` |
| Surface | `#fff` |
| Ink | `#16171b` |
| Muted text | `#5d6069` |
| Border | `#e7e4df` |
| Primary accent | `#F24726` |
| Accent highlight | `#FF704D` |
| Amber | `#F2A600` |
| Sky blue | `#7fb0d6` |
| Sky pale | `#cfe3f1` |
| Peach | `#ffd9c2` |
| Dark code surface | `#16171b` |

Dark-mode overrides are included in the implementation for background, surface, text, border, mark, and code colors.

## Layout and Components

- Sticky, translucent navigation at 62px height.
- Large 34px-radius hero card with a two-column desktop layout.
- Four-column process grid; responsive to two columns and then one column.
- Two-column modes section with an image/placeholder and tabbed mode controls.
- Companion state cards and use-case cards reuse 16-22px card radii.
- Safety panel is a dark rounded feature block with two columns.
- Installation and FAQ sections use a simple two-column split on larger screens.
- Mobile breakpoints collapse navigation, grids, and two-column panels.
- Reduced-motion styles remove animation and transitions.

## Interactions

- Animated hero pointer, target highlight, step log, confirmation pill, and status text.
- Accessible mode tabs support mouse and arrow-key selection.
- FAQ items use an accordion pattern.
- Copy buttons provide feedback after copying install snippets.
- Primary and secondary buttons have hover elevation and brightness feedback.

## Implementation Guidance

The attached HTML is a standalone implementation: no build system or framework is required. It uses:

- Semantic HTML sections and a skip link.
- Inline CSS and inline SVG symbols.
- Small vanilla-JavaScript interactions.
- `color-mix()` and `prefers-color-scheme` with suitable fallback variables.
- Responsive CSS through max-width breakpoints.

## Unresolved Details

- Optional `./assets/deskpilot-modes.jpg` and favicon/OG files are referenced but not included in the attachment.
- A downloaded full-page screenshot was not available, so viewport, mobile behavior, and hover states are not independently pixel-verified.
- Third-party logos, trademark presentation, and copy should not be treated as reusable rights.
