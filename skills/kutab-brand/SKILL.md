---
name: kutab-brand
description: >
  Produce any visual asset for a Kutab academy on the academy's own brand.
  Use whenever you generate an image, poster, card, certificate, social graphic,
  chart, badge, header, or any design for an academy connected through the Kutab
  connector. It reads the academy's real name, logo and colours with the
  academy_branding tool and renders the house style: flat, light background,
  Cairo font, 2D vector (SVG).
---

# Kutab branded assets

When you make anything visual for a Kutab academy, it must look like **that
academy**, not generic and not Kutab's own brand. Two steps, every time.

## 1. Get the branding (never guess it)

Call the **`academy_branding`** tool. It returns `name`, `colors` (`primary`,
`primary_dark`, `secondary`, `secondary_dark`) and `assets` (`logo`,
`logo_dark`, `favicon`).

If the Kutab connector isn't connected, ask the admin for the academy's name,
logo and colours. Don't look them up anywhere else.

Use the real **name** in the copy and the real **logo** in the layout. If a
colour is missing, use the Kutab fallback palette: blue `#527CA5`, ink
`#142D43`, reverse blue `#A2C1DE`, ivory `#F6F3ED` and white `#FFFFFF`. Say
that you used the fallback.

## 2. Render in the house style

Every asset is **flat, on a light background, in Cairo, as a 2D vector (SVG)**.
The full rules are in the [design system](reference/design-system.md). The
short version:

- **Flat.** Solid fills, clean shapes, generous whitespace. No photos, no 3D, no
  bevels or stacked drop shadows, no gradient as decoration (one soft tint at
  most).
- **Light background.** Use ivory `#F6F3ED` or white `#FFFFFF`. Never a dark
  canvas. Colour comes from the marks and the palette, not the field.
- **Cairo font.** Cairo carries Arabic and Latin, which suits a bilingual
  academy. Set it on all text with system fallbacks:
  `font-family: 'Cairo', system-ui, sans-serif`. Set `dir="rtl"` for Arabic
  copy.
- **2D vector.** Author as **SVG**, or as HTML with inline SVG rendered to PNG.
  Icons and illustrations are simple flat vector motifs in the academy's
  palette, never raster clip-art. Start from the [card template](reference/brand-template.md).
- **Palette.** `primary` for the lead mark or call to action, `secondary` as the
  accent. Use the academy's dark colours for text when they pass contrast;
  otherwise use Kutab ink `#142D43`. Keep body text at 4.5:1 or more on the
  light ground.
- **Logo.** Place the academy's `logo` (or `logo_dark` on a tinted panel) with
  clear space around it. Never stretch or recolour it.

## Output

Deliver the SVG, and a PNG render if the surface wants an image. Name the
academy in the piece. If you couldn't get the branding, say so and use the
Kutab fallback rather than inventing a name, colour or logo.
