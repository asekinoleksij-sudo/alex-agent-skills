---
name: alex-asset-pipeline
description: "Prepare production-ready original or authorized 3D assets and textures for interactive websites, with correct scale, provenance, glTF packing, color space, budgets and runtime validation. Use when importing or creating new decorative, architectural or product visualization assets."
---

# Asset pipeline

1. Inventory asset purpose, source, license/permission, required credit, intended camera distance and target device. Prefer original procedural or authorized assets; record uncertainty instead of inventing provenance. Use only supplied references and authorized inputs.
2. Normalize real-world units, pivot/origin, coordinate convention and mesh normals. Keep named material slots, meaningful nodes and transforms; do not flatten required animated hierarchies. Preserve original editable source and export separate runtime artifact.
3. Validate mesh bounds, topology, winding, degenerate faces, UV seams and tangents. For cutouts/transparency test alpha sorting and depth. Use genuine silhouette geometry where needed, baking only fine surface detail; never transfer incompatible baked attributes.
4. For glTF/GLB, check external references or embed intentionally; validate with available tooling and test actual loader. Keep base color/emissive color space distinct from normal/roughness/metallic data; handle texture dimensions and compression according to runtime support. Avoid unsupported extensions or include a tested fallback.
5. Budget by role: silhouette, visible detail, texture footprint, load time, draw calls. Spatially group repeat props for efficient instancing; compare mobile near/far. Only compress or decimate after visual comparison and preserve material/animation semantics.
6. Deliver source, optimized runtime, preview from three useful views, license/provenance manifest and byte/triangle/draw-call metrics. Verify network requests, missing textures and GPU fallback in the actual app, not only editor preview.
