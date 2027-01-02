---
name: mori-3d-matcha-scroll
description: Build a tactile 3D Three.js Matcha-Strawberry Latte luxury beverage landing page with ACESFilmic PBR glass/liquid materials, 360-degree orbit drag handle, 2x2 sprite floating botanical props, scroll-interpolated 4-pose glide, curved SVG textPath ribbon, and 3-layer seamless botanical sage stage (#B6D8A8).
---

# Mori 3D Matcha-Strawberry Latte Scroll Skill

Use this skill to transform generic flat cafe/beverage templates into a ₹5 Lakh studio-grade interactive 3D WebGL experience built on **Three.js** (`ACESFilmicToneMapping` PBR), tactile pointer physics, and calm botanical editorial typography.

## 1. Exact Design Tokens

```css
:root {
  --sage-glow: #B6D8A8;
  --sage-deep: #243828;
  --cream-spotlight: #F7FBF3;
  --cream-paper: #F7F3EA;
  --matcha-ink: #1C261E;
  --matcha-accent: #4A7C3A;
  --strawberry: #D94862;
  --oat-milk: #EFE7D8;
  --ease: cubic-bezier(0.22, 1, 0.36, 1);
}
```

## 2. The 5 Mandatory Three.js 3D Features

1. **Fixed 3D WebGL Canvas + ACESFilmic PBR Materials**
   - One fixed transparent `THREE.WebGLRenderer({ alpha: true, antialias: true })` layered over the editorial sections (`pointer-events: none` on canvas so buttons stay clickable).
   - `renderer.toneMapping = THREE.ACESFilmicToneMapping`, `toneMappingExposure = 1.08`, capped `pixelRatio` at `Math.min(window.devicePixelRatio, 1.8)`.
   - Layered clear iced cup built with `MeshPhysicalMaterial` (`transmission`, `roughness: 0.08`, `ior: 1.45`), bottom strawberry purée layer (`#D94862`), oat milk swirl (`#EFE7D8`), vibrant ceremonial matcha crown (`#4A7C3A`), floating crystal ice cubes, and brushed bamboo/metal straw.

2. **360° Orbit Drag Handle + 2×2 Sprite Floating Props**
   - Clean horizontal orbit drag bar below the hero (`role="slider"`, keyboard accessible) that adds smooth damped yaw rotation (`targetYaw`, velocity damping `0.90`).
   - 4 floating parallax botanical props arranged in a 2×2 depth field (matcha whisk foam speck, strawberry slice, crushed ice shard, toasted tea leaf) drifting subtly in opposite parallax to pointer and scroll.

3. **Scroll-Interpolated 4-Pose Glide**
   - Define 4 distinct scroll-linked camera/cup keyframe poses (`0.00` Hero Centered, `0.33` Story Tilt Left, `0.66` Ingredients Macro Right, `1.00` Order Dock Rest) and smoothly lerp position, rotation (`x/y/z`), and scale inside `requestAnimationFrame`.
   - Zero abrupt snapping; respects `prefers-reduced-motion: reduce`.

4. **Curved SVG `<textPath>` Ribbon Behind the 3D Canvas**
   - A full-width curved SVG `<path>` placed **behind** the WebGL cup (`z-index: 1` behind `z-index: 3`) carrying crisp uppercase monospace copy:
     `CEREMONIAL UJI MATCHA · FRESH STRAWBERRY PURÉE · COLD-WHISKED OAT MILK · MORI STUDIO`
   - Subtle horizontal scroll offset synced to `window.scrollY`.

5. **3-Layer Seamless Botanical Sage Stage + Organic Cream Wave**
   - Full-bleed background built from 3 layered radial gradients: warm spotlight (`#F7FBF3`), botanical sage glow (`#B6D8A8`), and soft deep-forest vignette (`#243828` edges).
   - Transition smoothly from the sage studio stage into the `#F7F3EA` cream ordering/menu section via an organic curved SVG wave divider.
   - Include a live size switcher (`12 oz / 16 oz / 20 oz` with `tabular-nums` prices) and tactile emerald/matcha `"✓ Whisking Fresh"` CTA morph.

## 3. Accessibility, SEO & Performance Gates
- Respect `prefers-reduced-motion`: disable scroll spin & float drift, keep static centered cup pose.
- Provide WebGL fallback SVG/CSS illustration if WebGL context is unavailable.
- Pause animation loop when `document.hidden` is true.
- Maintain `>= 4.5:1` text contrast, `44px+` touch targets, and visible `:focus-visible` outlines.
- Include valid semantic HTML5, `<title>`, `<meta name="description">`, Open Graph metadata, and `Product` JSON-LD.
