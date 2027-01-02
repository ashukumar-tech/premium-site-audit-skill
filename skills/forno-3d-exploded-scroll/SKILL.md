---
name: forno-3d-exploded-scroll
description: Build a luxury artisanal 3D food/product website (Forno Neapolitan Pizza) with a 3-layer Tuscan terracotta glow stage, 360-degree orbit drag, scroll-linked 3D pose glide, curved SVG marquee ribbon, interactive 4-layer 3D Exploded View, organic cream SVG wave divider, live size price switcher, and emerald "In the Oven" CTA morph.
---

# Forno 3D Scroll + 4-Layer Exploded View UI Skill

Use this skill when building or redesigning a luxury food, beverage, or flagship product landing page that must look like a custom ₹5 Lakh studio website instead of a generic flat AI template.

## Mandatory Pre-Flight Rules
- Animate only GPU-friendly `transform`, `opacity`, and `clip-path`.
- Respect `@media (prefers-reduced-motion: reduce)` across all scroll and drag animations.
- Ensure `44px+` touch targets, visible `:focus-visible` outlines, and `>= 4.5:1` contrast.
- Never use generic purple SaaS gradients, rounded white box cards around the hero product, or fake review badges.

## Design Tokens
```css
:root {
  --terracotta: #EBB58C;
  --terracotta-deep: #3A1B12;
  --cream-spot: #FFF1E2;
  --obsidian: #0A0A0B;
  --paper-cream: #F6EFE6;
  --ink-warm: #231814;
  --ink-light: #F3EFE6;
  --emerald: #147A4B;
  --emerald-bright: #1FA366;
  --ease: cubic-bezier(0.22, 1, 0.36, 1);
}
```

## The 6-Step Transformation Spec

### Step 1: Seamless Tuscan Terracotta 3-Layer Glow Stage + 3D Perspective Hero
- Build a full-bleed (`100vw`) atmospheric hero stage with 3 stacked lighting layers:
  1. Base radial Tuscan terracotta glow (`#EBB58C` fading to `#24100B` / `#0A0A0B`).
  2. Warm cream key spotlight (`#FFF1E2` at `18–26%` opacity) centered behind the hero pizza.
  3. Soft edge vignette keeping editorial typography razor-sharp.
- Frame the pizza inside a `perspective(1200px)` container with zero boxy card borders.

### Step 2: 360° Interactive Orbit Drag Handle + 4 Floating Parallax Props
- Support pointer/touch drag on the hero stage to smoothly rotate the pizza (`rotateZ` + subtle `rotateX/Y` tilt) with inertia.
- Surround the hero with 4 floating ingredient props (basil leaf, cherry tomato, garlic clove, red chili flake) drifting on subtle scroll/pointer parallax depths.

### Step 3: Scroll-Linked 3D Pose Glide + Curved SVG Marquee Ribbon
- Bind vertical scroll progress (`0 -> 1`) to smoothly glide and tilt the pizza from overhead view to a dramatic 3/4 editorial angle.
- Add a curved SVG `<textPath>` marquee ribbon (`WOOD-FIRED AT 485°C · 48H SOURDOUGH · SAN MARZANO DOP · `) sweeping behind the transition.

### Step 4 (Showstopper): Interactive 4-Layer 3D Exploded Anatomy
- Load the 4 pre-sliced transparent WebP layers from `skills/forno-3d-exploded-scroll/assets/`:
  1. `burrata-basil.webp` — **Burrata & Basil** (creamy Pugliese burrata + fresh basil leaves)
  2. `san-marzano-dop.webp` — **San Marzano DOP** (crushed Campanian tomato sauce + fior di latte)
  3. `sourdough-48h.webp` — **48h Sourdough** (cold-fermented blistered Neapolitan crust)
  4. `lava-stone-485c.webp` — **485°C Lava Stone** (volcanic deck bake for leopard charring)
- Provide BOTH scroll-driven vertical layer separation AND an interactive **Explode / Assemble** toggle button.
- Connect every floating layer with `1px` warm-ink hairline leader lines and crisp uppercase `JetBrains Mono` callout labels.

### Step 5: Organic Cream SVG Wave Divider + Live 10"/12"/14" Size Switcher
- Transition cleanly from the dark terracotta stage into a warm cream editorial ordering section (`#F6EFE6`) using an organic curved SVG wave divider.
- Include interactive **10" / 12" / 14"** size chips with a sliding active marker and smooth `tabular-nums` price updates (`₹549` / `₹749` / `₹999`).

### Step 6: Tactile Press + Emerald `#147A4B` "✓ In the Oven" CTA Morph + Cart Badge Pop
- Physical `:active` press feedback (`transform: scale(0.95)`).
- On click, morph the CTA cleanly: Idle (`Add to Oven`) → Working (`Firing 485°C...`) → Emerald Success (`#147A4B`, `✓ In the Oven`) while incrementing the sticky cart badge with a spring pop animation.

## Reference Starter & Assets
- Starter HTML: `skills/forno-3d-exploded-scroll/starter/forno-pizza-website.html`
- Exploded WebP Layers: `skills/forno-3d-exploded-scroll/assets/`
- Live Guide: `https://tech.arnzo.com/prompts/forno-5-lakh-3d-pizza-exploded-view-prompt`
