# Kutab academy card template

A 1200×628 card in the house style: flat, light background, Cairo, 2D vector.
Build it as an SVG with the layout below, filling each role with the academy's
values from `academy_branding`.

## Colour roles

| Role | Academy value | Fallback |
|---|---|---|
| Primary | `colors.primary` | `#527CA5` |
| Secondary | `colors.secondary` | `#A2C1DE` |
| Ink (text) | a dark academy colour that passes contrast | `#142D43` |
| Ground | light background | `#F6F3ED` |
| White | | `#FFFFFF` |

## Layout (x and y in pixels from the top left)

| Element | Placement | Style |
|---|---|---|
| Ground | full card, 1200×628 | Ground colour |
| Brand tint | circle centred at 1140, 70, radius 360 | Primary at 6% opacity, one only |
| Logo | x 72, y 66, height 56, width to its own ratio | `assets.logo`; if there is no logo, set the academy name here instead |
| Academy label | baseline at x 74, y 250 | Cairo 700, 22px, Primary |
| Title | baseline at x 72, y 322 | Cairo 800, 66px, Ink |
| Subtitle | baseline at x 74, y 382 | Cairo 500, 27px, Ink at 72% opacity |
| Motif panel | rounded square 300×300, corner radius 36, top left at 790, 180 | Primary at 8% opacity |
| Motif | inside the panel | see below |
| Footer rule | x 72, y 556, 1056×2 | Ink at 10% opacity |
| Footer text | baseline at x 74, y 590: "academy name · on Kutab" | Cairo 500, 18px, Ink at 72% opacity |

Text uses `font-family: 'Cairo', system-ui, sans-serif`.

## Motif: open book with a check

Draw it flat, inside the motif panel:

- Left page: a quadrilateral in Primary, leaning outward from the spine.
- Right page: the mirror of the left page, in Secondary.
- Spine: a short vertical line in Ink, 3px, round caps, where the pages meet.
- Check badge: a White circle, radius 30, with a 3px Secondary outline, above
  the right page, holding a Secondary check mark (5px, round caps and joins).
- Sparkle: a small four-point star in Secondary, above the left page.

Swap the motif for a calendar, graduation cap or certificate ribbon when the
asset is about those, in the same flat style.

## Notes

- Arabic copy: set `dir="rtl"`, use `text-anchor="end"` and measure each x from
  the right edge (x becomes 1200 minus the value above). Move the logo to the
  top right.
- A standalone .svg file needs the standard SVG namespace on its root element.
- Give the root element `role="img"` and an `aria-label` with the title.
