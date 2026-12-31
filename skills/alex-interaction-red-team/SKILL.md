---
name: alex-interaction-red-team
description: "Find user-facing interaction failures in complex scroll, 3D, timelines, dashboards and adaptive UI through adversarial but safe state-transition testing. Use when attractive UI still feels broken, laggy or inconsistent."
---

# Interaction red team

- Define 3-5 core actions a real visitor performs. Build a small transition matrix: initial, loading, ready, interrupted, changed viewport, hidden/reopened, error, repeated input, reset. Identify expected invariant after each transition (focus, navigation, selection, scroll, content, state).
- Reproduce bugs through real input on a preview: rapid scroll then reverse; keyboard vs touch/pointer; resize halfway through animation; repeated open/close; click while loading; Escape/back; reduced-motion from first render; error/retry. Don't generate loads against live services.
- Verify scroll positions, input ownership, wheel behavior, timeline state, click regions, accessible names, focus order, overlay dismissal, and body scroll unlock. For 3D, verify clipping, camera bounds, pause/resume and fallback. Avoid relying on artificial direct internal state changes as proof of the user path.
- Log only compact transition evidence and identify the first failing invariant. Isolate event/state ownership, cancel stale callbacks, restore coherent final state and keep user intent. Fix the smallest causal component instead of rewriting unrelated UI.
- Re-run failing sequence, one reverse sequence, one adjacent breakpoint or input type; treat emulation as emulation. For changes spanning two widgets, test their handoff. Report exact reproduction, expected vs actual, fix and evidence; explicitly mark untested cases.
