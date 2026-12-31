---
name: make-website-beautiful
description: Use when the user says "сделай сайт красивее", "улучши внешний вид сайта", "make this website prettier", or explicitly requests a visual-only website polish. Audit the existing visual design, create a detailed project-specific improvement prompt, execute it, and visually verify the result. Preserve functionality, content, business logic, and navigation. For broader UX, SEO, architecture, or performance improvement, use the corresponding broader workflow instead.
---

# Сделай сайт красивее

Improve an existing website's visual quality, craftsmanship, and coherence without turning it into another product. Excellent results should look intentionally designed and distinctive, not generically decorated.

## Scope

- Preserve pages, content meanings, approved brand identity, routes, links, forms, integrations, authentication, data behavior, analytics, feature set, and primary action priority. Respect explicit reference fidelity and any sections or components the user locked.
- Refine visual hierarchy, layout spacing, proportions, colors, typography, imagery, component presentation, states, and decorative motion. Visual layout adjustments are fine if they do not alter primary task flows or conceal content/actions. Do not rewrite business copy, change navigation behavior, add functionality, change authentication, or replace a live backend.
- Preserve usability and accessibility. Correct visual issues that affect legibility/focus/contrast/touch targets as part of the design pass, but do not broaden the job to a full accessibility or performance overhaul. Prevent visual-related performance regressions.
- Never add a gratuitous 3D scene, glass effect, gradient, animation, shadows, or extra cards just to make the site look "premium". Match the purpose and existing design system; when the site already has an intentional style, improve that style.

## 1. Baseline visual audit

Find the actual editable website and inspect the entrypoint, representative pages/components, styles/tokens, assets, and constraints. Read existing reference images, brand guidance, and project instructions. Run the real site in a suitable local or preview environment when available. Capture baseline screenshots at fixed desktop and mobile viewports, including meaningful non-default states (focus, menu, form errors, modal, loading) where they exist. Note the route, viewport, theme, state, time/scroll/camera if relevant. Do not substitute a static mockup for a live website.

Make a compact issue register: exact route/component, observed defect, evidence, visual impact (high/medium/low), and proposed direction. Separate facts from design judgment. Inspect page coherence, not just the hero. If the URL is all that is available, audit read-only; do not claim implementation without editable source.

## 2. Generate the execution prompt

Read [references/visual-pass.md](references/visual-pass.md), then write a **project-specific, detailed improvement prompt** in working notes before editing. It must specify the actual pages/selectors/components/files, design direction and references, preserved elements, per-pass visual issue, proposed concrete change, stack-appropriate implementation, measurable/visible acceptance criterion, and dependencies or regression risks.

Cover all 12 visual passes in the reference; mark genuinely irrelevant passes N/A with a reason rather than inventing tasks. Include visual priorities, target viewports/states, a concise edit sequence, constraints and validation matrix. The prompt is an execution brief, not the final deliverable. Do not merely return it unless the user requests prompt-only.

## 3. Execute and inspect

Apply the prompt using the existing stack and design system; reuse tokens/components where possible. Work in the authorized editable target; preserve unrelated changes. Prioritize high-impact changes; review visually between significant batches and fix clear issues rather than accumulating effects. Keep changes scoped; no unsolicited replatforming, new dependencies, third-party data collection, publishing, or deployment.

## 4. Verify the actual result

- Compare baseline and after screenshots at matching route, viewport, theme, scroll/time and state. Test at least desktop and mobile; where relevant, intermediate width, light/dark theme, zoom, long/localized content and interactive visual states.
- Exercise existing relevant behaviors through the real interface: key navigation, forms in safe test conditions, keyboard/focus, menu/modal, and mobile touch/scroll. Ensure no clipping or horizontal overflow, unreadable text, loss of focus visibility, new layout shifts, broken layering, or obstruction.
- Run existing build, lint, typecheck and relevant tests where available. Check browser console and performance indicators tied to changed visual assets/animation, comparing the same environment. Never claim Lighthouse, Core Web Vitals, FPS, real-device checks or screenshot comparisons that were not actually measured. Fix regressions and repeat failing checks.
- End with compact evidence: changes by visual pass; before/after views and exact conditions where possible; verified checks; unchanged functionality; N/A, unsupported or blocked items; remaining limitations; and where to inspect the actual edited site. If browser/rendering or source access is unavailable, clearly state which results are unverified or blocked. No deployment unless separately authorized.
