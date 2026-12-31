---
name: product-isometric-explainer
description: Design interactive isometric SVG and optional 3D product explainers for cameras, watches, appliances, furniture, and other ordinary consumer objects. Use for annotated cutaways, product assembly views, and educational visuals; not engineering or design of weapons.
---

# Product isometric explainer

Draw a coherent physical object with a consistent camera, material shading, and readable callouts. For commercial sites prefer the real supplied product dimensions and photographs; use labeled illustrative geometry when only a visual reference exists.

- Start with a single object and one meaningful interaction. Use native scrolling or a simple accessible range/step control, not a second nested scroll area. A static poster should explain the same object without motion.
- Choose one isometric projection and fixed drawing scale. Layer visible SVG faces in deterministic depth order, using restrained light/mid/shadow tones, crisp silhouettes, and thin consistent outlines. Group moving pieces so labels and callouts stay attached.
- For an exploded view of an ordinary product, use reversible eased offsets and stable part IDs; ensure paths do not obscure the main silhouette. Do not fabricate product performance or claimed technical specs.
- Keep only actionable labels in the foreground. At mobile widths maintain touch targets, readable text, a reduced-motion state and a static fallback.
- If true 3D is justified, load it on demand and reuse the existing Three.js skills. Verify actual visual frames at desktop/mobile and the controls with keyboard and real browser QA.

Inspiration: https://github.com/wheresryan22/anatomy (general-purpose visual explainer ideas, not its technical examples or code). This is a compact original workflow tailored to benign client and portfolio graphics.
