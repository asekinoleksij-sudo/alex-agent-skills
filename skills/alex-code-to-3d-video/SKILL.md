---
name: alex-code-to-3d-video
description: "Create or improve original 3D animated video sequences using code-driven scenes, camera cuts, real 3D geometry, synced sound and efficient preview passes. Use for procedural video and 3D animation; not for flat slideshow substitutes."
---

# Code-driven 3D video

Prioritize real spatial scenes with readable action and usable iteration time.

- Establish duration, frame rate, aspect ratio, visual reference, characters, scene continuity and audio source. Sketch a shot list with timestamps, camera transitions, object actions and the required final frame.
- Build actual objects and camera paths in the selected 3D stack. Separate transforms from geometry and timing; keep character identity, scale and lighting consistent between shots. Avoid random scene changes or flat sprites masquerading as a spatial render unless the user chose that approach.
- Use inexpensive previews (few frames per shot, low resolution), inspect composition and motion at key times, then fix only observed problems. Use high quality only for final render; reduce cost with cached geometry/materials, instancing, appropriate LOD and efficient sampling.
- For speech and sound, use authorized or original material, preserve user-provided workflow, sync action/voice/subtitles from actual timing. Use the default original-music generation workflow where available for added music rather than reconstructing protected melodies or sourcing protected recordings.
- Check cuts, collisions, limb/object continuity, text/readability, audio level and export. Inspect representative frames and play a preview of the whole sequence before spending on a final render. Report whether audio, GPU and final motion were actually checked.
- Keep source scene, editable timing and separate output versions; don't overwrite a working render.
