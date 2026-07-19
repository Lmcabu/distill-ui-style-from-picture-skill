---
name: visual-style-distiller
description: Distill the transferable visual language of a reference image — photograph, illustration, artwork, or UI screenshot — into an original design token system and a standalone index.html that captures its feel. Use when the user provides an image and asks to generate a frontend in that style, extract a design system from it, or make a page "feel like" the image. Do not use for pixel-perfect cloning, reproducing brand assets, or plain image description.
---

# Visual Style Distiller

Turn a reference image into an original, working `index.html`.

The reference is a design teacher, not a blueprint: extract the reasoning behind its look, then design independently.

## Workflow

1. **Classify** the reference (see below) — this decides how to read it.
2. **Characterize** its visual language: temperature, saturation, density, edge quality, mood.
3. **Derive tokens**: a CSS variable system appropriate for a UI, not sampled pixels.
4. **Design & implement** a standalone `index.html` (inline CSS, no build step, no external dependencies except Google Fonts).
5. **Self-check** against the guardrails, then deliver.

Unless the user asks for analysis only, always produce the `index.html`.

## Step 1 — Classify the reference

**UI screenshot / mockup** → read directly. Component structure, spacing, and type hierarchy are visible decisions; abstract the principle behind each, don't trace the layout.

**Photograph / illustration / artwork** → translate, never read literally. There are no UI decisions in the image; every quality must be converted (Step 2 tables).

**Mixed set** → the shared qualities are the signal; the variation shows what's non-essential.

## Step 2 — Translate visual qualities into UI decisions

This is the core of the skill. For non-UI references, use these mappings:

| Visual quality in the image | UI translation |
|---|---|
| Atmospheric depth (foreground → background haze) | Layered surfaces, elevation strategy |
| Light quality (harsh/soft, warm/cool) | Shadow character, overall brightness |
| Saturation (vivid / muted / desaturated) | Palette vibrancy of tokens |
| Texture (grain, fabric, stone) | Low-opacity surface texture, border character |
| Spatial density (open vs crowded) | Whitespace density, content packing |
| Edge quality (sharp / soft / blurred) | Radius scale, shadow diffusion |
| Color temperature | Canvas and surface warmth |
| Implied era or mood | Typography personality |

Edge quality → radius scale:
- Organic, rounded natural forms → gentle radii (4–10px)
- Architecture, straight horizons → minimal or zero radius
- Soft blur / bokeh → diffuse shadows, soft focus states
- Crystalline, angular → clean borders, tight spacing

Typography from mood (image has no type to read):
- Organic, pastoral → humanist serif/sans (Lora, Source Serif)
- Urban, constructed → geometric/condensed sans (DM Sans, Barlow)
- Soft, warm, handmade → rounded sans or bracketed serif (Nunito, Merriweather)
- Literary, editorial → classic serif (Playfair, Freight)
- Minimal, clinical → neutral sans (Inter)

Motion from energy:
- Still, calm scenes → slow fades (300–500ms, ease-out)
- Dynamic scenes → fast directional transitions (150–250ms)
- Busy scenes → micro-interactions only, no added noise

**Never sample hex values from a photograph.** The colors are light values, not design decisions. Characterize instead — temperature, saturation level, value range, dominant hue family, accent presence — then derive UI-appropriate tokens from that character.

## Step 3 — Token output format

Emit a compact system before writing HTML:

```css
--color-canvas        /* page background */
--color-surface       /* cards, bubbles */
--color-text-primary
--color-text-secondary
--color-accent
--color-border
--radius-sm / --radius-md / --radius-lg
--space-1 ... --space-8
--shadow-soft
```

Name each color with a one-line rationale tying it back to the image character.

## Step 4 — Implement index.html

- Single file, inline `<style>`, Google Fonts import allowed, no frameworks.
- Semantic HTML, visible focus states, sufficient contrast, `prefers-reduced-motion` respected.
- Responsive: mobile-first, verify at ~380px and ~1200px.
- Spend boldness in one signature element; keep everything else quiet.
- Defer to the Anthropic frontend-design skill for general quality standards and anti-patterns.

## Originality guardrails

One rule, applied everywhere: **take the principles, never the expression.**

Do not reproduce logos, brand names, mascots, illustrations, photographs, proprietary icons, exact copy, exact layout geometry, or recognisable decorative motifs from the reference. Do not describe the result as a clone. If the user asks for an exact clone of a recognisable product, produce an original implementation of its general qualities instead and say so. A viewer may recognize a shared sensibility but must not mistake the result for the source.

## Worked example

**Input:** a photograph — an alpine meadow with wildflowers in soft focus foreground, a lone wooden hut in the middle ground, dense forest and snow-capped peaks receding into atmospheric haze.

**Classification:** photograph → translate, don't read.

**Character:** warm-cool tension at low saturation; compressed value range (matte, no pure blacks or whites); four distinct depth planes creating a layered open scene; soft bokeh edges in foreground, rolling organic contours throughout; mood: calm, unhurried, pastoral, editorial.

**Derived tokens:**
```css
--color-canvas: #f5f3ef;   /* warm off-white of morning haze, not paper white */
--color-surface: #faf9f6;
--color-accent: #4a6741;   /* muted forest green from tree line, not the bright meadow */
--color-text-primary: #2a2a24;  /* warm dark — photo has no pure black */
--color-text-secondary: #6b6b5c;
--color-border: #e2ddd6;
--radius-lg: 10px;         /* rolling hills + bokeh = soft but not pill-shaped */
--shadow-raised: 0 6px 28px rgba(42, 32, 18, 0.10);  /* warm-tinted, diffuse — like soft overcast light */
```

**Typography:** pastoral/organic mood → Lora (humanist serif) for display, Inter 300 for body. Open spatial density → generous leading (1.75), loose tracking on labels.

**Motion:** completely still scene, no motion blur → `duration: 500ms`, `ease-out`, fade-only entries. No bounce, no slide.

**Whitespace:** four depth planes of open sky and meadow → section padding matches that openness (`padding-block: 96px`). A dense image would produce a tighter layout.

**Card gradients:** each card's background evokes a different alpine region's depth-plane logic (dark earth at bottom → lighter sky at top) using the photo's palette character — not colors copied from the photo, but the same layering principle the photo taught.

**Result:** a mountain travel discovery UI (Alpenweg) — nav, hero with editorial serif headline, three landscape-gradient route cards, footer. Feels derived from the photo's sensibility without reproducing it.

## Triggers

- "Use this image as the visual reference and generate index.html"
- "Make a page that feels like this photo"
- "Extract a design system from this illustration"
- "参考这张图的风格生成前端" / "把这张图的视觉感转成 UI" / "蒸馏这张图的设计风格"

## Non-triggers

- Plain image description or editing
- Copying source code from another product
- Tasks with no frontend component