---
name: alex-webgl-instant-start
description: "Reduce cold-load time to the first visibly rendered interactive 3D frame on websites with WebGL, progressive asset upgrades and truthful fallback. Use when 3D loads late, stays behind a photo, stutters on initialization, or large assets block entry."
---

# Instant 3D entry

1. Establish cold and warm baselines from navigation start, first meaningful 3D frame and first responsive input. Record network waterfall bytes, dependency critical path, CPU/JS long tasks and shader compile timing. Test the actual page; distinguish photo/poster/text from a genuine canvas frame.
2. Start a bounded WebGL capability check and scene import without awaiting scroll, idle or a manual launch when 3D is the requested hero. Render an inexpensive but recognizably authentic scene first: camera, core geometry, basic lighting, low-resolution or default material until assets arrive. Do not present a blank canvas, fake screenshot or unrelated prototype as loaded 3D.
3. Move noncritical assets off the first-frame path: heavy HDR, AO, high-res textures and interior-only geometry/lighting load on demand or progressively; reuse existing compact formats, don't change lightmap/vertex associations. Preload only measured critical assets; cap concurrency, cache promises, handle failed fetches, use lower initial DPR/shadow resolution. Preserve intent and avoid long blocking construction, shader recompilation spikes and uncontrolled GPU allocations.
4. Promote individual quality levels atomically once ready; maintain camera pose/scroll, preserve input/focus, avoid flashes or camera jumps. Use frame-time hysteresis to adjust DPR/effects. Keep adaptive quality honest and explicitly check desktop/mobile and reduced motion.
5. If WebGL genuinely unsupported, context lost or initialization times out, show accessible photo fallback with clear status and optional explicit retry; no indefinite spinner, no false success. Cancel stale async work and release owned resources on exit.
6. Measure same page version and device conditions cold/warm, time to first actual frame, critical bytes fetched before frame, p50/p95 frame intervals while interacting, refresh/reverse and fallback. Verify before deploying; report tradeoffs, not guaranteed FPS.
