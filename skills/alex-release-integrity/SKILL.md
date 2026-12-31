---
name: alex-release-integrity
description: "Prepare or publish verified upgrades to existing websites, 3D demos, portfolios and static hosting releases. Use for integrating local/cloud patches, preview deployment and production updates while preserving every existing route."
---

# Release integrity

Never replace a working release with a visually appealing partial build.

- Identify the exact target, current version/commit/deployment, audience and complete source or asset manifest. Prefer canonical source. If only a public snapshot is available, establish completeness and exact immutable baseline before considering an authorized update; a copied index or older ZIP is not a full release.
- Stage separately and verify source hashes/unique patch anchors before editing. Apply only the intended delta; preserve existing UX, accessibility, forms, data flows, cache behavior, and prior fixes. Do not overwrite integrated files with a stale local renderer bundle.
- Compare full manifest, expected paths, relative imports, cache-busted changed assets, existing URLs, and actual public-facing metadata. Keep private artifacts, secrets and internal files out of public builds.
- Test static integrity, important user flows, mobile/desktop behavior, and any renderer-specific fallback. For uncertain GPU performance/reporting, distinguish actual device measurements from CPU or headless checks.
- If replacing a deployment, preserve predecessor for rollback. Preview privately when appropriate. Publish only to the requested destination/audience; do not widen access to owner-private review sites or contact clients as a side effect.
- Verify the deployment's returned success and site contents/access; don't confuse upload, commit, or source checkout with successful live release. If a partial download, authorization failure, or missing asset prevents safe release, keep staged work intact and report exact blocker instead of trying a partial upload.
- Handoff: link, version/commit, changed scope, verified checks, remaining caveats and rollback reference.
