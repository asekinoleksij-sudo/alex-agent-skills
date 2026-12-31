---
name: alex-offline-resilience
description: "Design or repair recoverable local/cloud development workflows for power outages, interrupted exports and disconnected computers, retaining verified project state and safely resuming without duplicate writes."
---

# Power-cut and disconnect resilience

- Keep writes transactional: render/export/build into a distinct candidate path, verify artifact and end marker, then atomically switch a manifest or pointer when supported. Never replace the active known-good build with a partial result.
- For long jobs, define a checkpoint unit (scene, frame range, asset, migration step). Persist small manifest with source version, inputs/hash, options, completion and artifact path. Validate checkpoint before reuse. Do not serialize secrets or private user content into handoffs.
- Recovery: inspect actual candidate and manifest, compare input hashes, verify output size/content and restore required dependencies. Resume incomplete units only; if source changed invalidate only affected units through explicit dependencies. Detect stale processes and locks without killing unrelated work.
- Keep local-only files and cloud-capable tasks separate. Before dispatch, confirm needed inputs are available and authorized; no assumption of live PC after power loss. Copy deliverables through supported authorized channels; hash on both ends.
- For user applications save durable draft state and recovery affordances; distinguish unsaved changes from committed state. Test using synthetic interrupted workflows, not forced shutdowns or risking user files.
- Report checkpoint, verified completed units, pending units, how to resume, rollback path, and any device unavailable. No automatic destructive cleanup, duplicate deployments, silent overwrite or pretending cloud execution has local inputs.
