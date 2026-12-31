---
name: alex-scroll-motion
description: "Implement or repair reference-driven scroll animation, sticky 3D scenes, camera choreography, exploded views and synchronized page backgrounds. Use when scroll behavior or motion fidelity matters; not for ordinary static pages."
---

# Scroll motion

Make the motion itself match the intended experience, not just the first frame.

- Capture the reference behavior at the beginning, 25%, 50%, 75%, end and reverse scroll; distinguish page movement, camera orbit, geometry transforms and UI layers. When no reference is available, label assumptions.
- Map actual native scroll to normalized progress over the complete sticky section. Sample progress continuously; distribute motion and object separation throughout the interval. Avoid delayed threshold-only animations or an explosion that appears solely at the end.
- For an assembly, define each component's home pose, purposeful offset/rotation, hierarchy and collision clearance. Use deterministic transforms from a single progress value; reversing returns exactly to the original pose. Do not animate layout by fighting native scrolling.
- Keep DOM overlays and scroll background in the same coordinate model. Maintain touch, wheel, keyboard and browser navigation. Preserve meaningful interactions, focus, layout and pointer behavior.
- Ease camera and object motion independently when appropriate; cap smoothing lag and avoid jumps when scroll stops, reverses, or the frame rate drops. Do not add an extra scroll container unless explicitly designed.
- Check reduced-motion and mobile aspect ratios. Supply stable non-WebGL fallback; pause inappropriate animation when offscreen or tab hidden.
- Verify real scroll at multiple intermediate positions and both directions, including a fast scroll and resize. Capture matched frames and test the actual user input, not merely calling internal setters.
- Report what was visually observed and what was simulated. Never claim a reference match from only a static endpoint.
