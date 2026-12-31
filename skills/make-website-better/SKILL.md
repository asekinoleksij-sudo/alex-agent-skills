---
name: make-website-better
description: "Perform a comprehensive website audit, write a detailed project-specific improvement prompt, implement it, and verify usability, visual design, responsiveness, performance and functionality. Trigger: «сделай сайт лучше», «улучши сайт», or an explicit request for comprehensive website improvement. For purely visual requests use make-website-beautiful instead."
---

# Make the website better — audit, prompt, execute, verify

The outcome is an observably better working website, not a generic critique or a cosmetic facelift. Keep the product, approved brand, actual data and business logic recognizable; prioritize ease of use and real reliability, then aesthetics and speed. Do not silently change business rules, prices, integrations, legal statements, payment flows, permissions, analytics, user content or deployment configuration. Do not publish without separate authorization.

## 1. Establish the baseline before editing
- Find the actual editable source, entry points, project instructions, route map and design reference (if supplied). Inspect only relevant files and existing tests; identify stack, constraints, user tasks, target devices, expected integrations and what must stay fixed. Avoid rewriting a functioning project.
- Run the existing app/build locally or in an isolated preview, inspect the real rendered pages desktop/mobile and representative states, capture before screenshots at named viewports. Test the most important journeys end to end with synthetic data and no real purchases/sends. Record observed broken controls, layout, console/HTTP errors, network/CPU evidence and baseline performance using available tools. If a surface cannot run, mark the baseline limited; never fabricate a screenshot, Lighthouse score, GPU speed or successful flow.
- Identify both valuable strengths and failures. Read [the audit matrix](references/audit-matrix.md) and evaluate every row as applicable, N/A with reason, or blocked. Separate severity from preference. Prioritize blocking experience/data loss first and low-cost high-impact changes.

## 2. Generate the complete project-specific execution prompt
Write the plan in the current working notes or an agreed task artifact before coding. Translate each relevant audit row into concrete work; no recycled generic checklist. Include:
1. Target and business/user outcomes, current strengths, constraints and non-goals.
2. Baseline (actual evidence and confidence) and issue inventory, ranked P0 broken/unsafe, P1 major friction, P2 polish/performance, P3 optional. State source locations or routes, viewport, reproduction and expected behavior.
3. A detailed numbered implementation brief covering each relevant matrix pass: write actual components/files, defects, desired result, practical method in the existing stack, dependency/order, a test and acceptance criterion, plus tradeoffs and rollback boundary. N/A and blocked passes still appear, with rationale. Define clear per-route/device performance and usability targets from baseline, rather than arbitrary score promises.
4. Test matrix, regression protection and final evidence. For independent work, divide by non-overlapping scope and merge once; if no parallel execution is available, do it sequentially. Reuse suitable installed skills (e.g. visual/3D when applicable) without redundant audits.
The prompt is a work order, not the deliverable. Execute it in the same task unless the user explicitly asks for only a prompt or audit.

## 3. Execute in sensible increments
- Fix blockers and core workflow first. Use existing components, design tokens, build tools and tests. Avoid new libraries or expensive assets unless justified. Maintain responsive, accessible, keyboard/touch-friendly controls.
- Implement visual hierarchy and consistency with discernible taste, not template gradients, gratuitous animations or decoration that obscures tasks. Optimize actual bottlenecks; preserve quality, real content and features rather than gaming metrics.
- Test each group of changes before moving on. Where a finding conflicts with a user choice, preserve that choice or explain the tradeoff. Do not submit external forms, modify live accounts or expose sensitive configuration as part of an audit.

## 4. Verification and completion gate
- Re-run the same representative workflows and comparable baseline screenshots, viewports, build/tests and performance conditions. Inspect the actual rendered result, including text/image overflow, keyboard/focus, form errors, touch and reduced motion. When possible compare first visible frame and performance on real target device; otherwise report available lab checks vs missing field/hardware evidence.
- Fix measurable regressions; re-test changed areas until the relevant checks pass or a genuine blocker is documented. Never claim an improvement merely because code was written.
- Deliver actual edited files or preview. Report before/after evidence, concise prioritized changes, per-pass status (verified / implemented-unverified / N/A / blocked), performance deltas and remaining risks. Preserve rollback/review path. No unrequested deploy.
