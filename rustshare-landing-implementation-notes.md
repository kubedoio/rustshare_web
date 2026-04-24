# RustShare Landing Page — Implementation Notes for Anti Gravity

## Core Instruction
Rebuild the attached Stitch reference as a production-quality landing page.
Do not redesign it.
Do not add new sections.
Do not remove sections.
Do not change the copy structure.

---

## What Anti Gravity Should Do

- Recreate the final Stitch layout faithfully
- Use production-ready structure and styling
- Replace temporary or placeholder visuals with the provided final assets
- Preserve the palette, typography direction, spacing rhythm, and section order
- Improve implementation quality, responsiveness, and polish without changing the design direction

---

## What Anti Gravity Must Not Do

- Do not redesign the landing page
- Do not invent a new aesthetic direction
- Do not replace the copy with new marketing language
- Do not add extra sections, badges, metrics, or trust claims
- Do not insert fake product screenshots
- Do not reintroduce terminal-heavy visuals for the Open Source section

---

## Production Expectations

### Layout
- Desktop-first, responsive implementation
- Faithful to the Stitch reference
- Strong section rhythm and clean spacing

### Typography
- Preserve the current display/body relationship
- Headline serif usage should remain selective and controlled
- Body and UI typography should remain clean and readable

### Color
- Preserve the warm ivory / sand palette
- Keep orange restrained
- Avoid pink drift

### Surfaces
- Preserve the current calm card surfaces
- Avoid glossy glassmorphism
- Avoid flattening everything to bright white

### Assets
- Use the provided real product visuals and GitHub crop
- Keep visuals believable and product-true

### Buttons / CTAs
- Keep current CTA labels exactly as defined in the copy file
- Do not introduce new CTA wording

### Footer
- Keep minimal and refined
- No unnecessary extra links or decorations

---

## Recommended Implementation Order

1. Rebuild page shell from the Stitch reference
2. Apply final copy exactly
3. Insert final production assets
4. Polish header and footer spacing
5. Tune responsive behavior
6. Wire real links

---

## Source Hierarchy

Use the following order of truth:

1. `rustshare-landing-copy.md`
2. `rustshare-landing-assets.md`
3. `rustshare-landing-links.md`
4. Final Stitch screenshot
5. Stitch HTML as implementation reference only
