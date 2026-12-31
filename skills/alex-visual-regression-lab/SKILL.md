---
name: alex-visual-regression-lab
description: "Diagnose a visual regression or prove that a web/3D redesign actually improves, using controlled captures, crop comparisons and reproducible acceptance gates. Use after changes when screenshot quality, breakpoints or lighting could regress."
---

# Visual regression laboratory

- Freeze baseline commit, browser build, device pixel ratio, viewport, fonts, asset versions and camera state. Capture with identical settings, fixed animation progress and deterministic random seed. Never compare mismatched perspective or a photo to a render with raw pixel metrics.
- Test the actual served build, not screenshots from a different staging version. Record route, viewport, quality, scene mode, camera/scroll state and console errors for each capture. Capture first paint/loading separately from stable state.
- Choose inexpensive coverage: hero and one representative secondary view; mobile portrait; worst breakpoint; 3D near/far and clay when relevant. For scroll test 0/25/50/75/100% and reverse. For a bug capture just before and after the failing boundary.
- Compare aligned screenshots at full scale and crop suspect regions. Mask only documented nondeterministic areas; never mask the changed component. Pixel difference is a locator, not an aesthetic score. Annotate 3-5 real differences and categorize geometry, layout, material, shadow, typography, motion or fallback.
- Check visual change against acceptance: identical unchanged regions, improved target, no clipping/overdraw, legible type, stable affordances, valid fallback. Compare a representative motion sequence if a static screenshot hides drift.
- If no actual render is available, mark evidence absent and preserve a test recipe; do not fabricate screenshots or pass. Save a compact before/after montage and machine-readable capture index, not hundreds of screenshots. Fix the largest visible defect then recapture the affected states.
