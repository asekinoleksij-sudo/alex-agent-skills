# Visual Improvement Prompt — 12 passes

Use this as an audit and execution-prompt generator, not a universal redesign recipe. Tailor the proposed work to observed defects and the site's domain, audience, existing brand, technology, references and actual layout. Preserve an approved design or a well-functioning component even if aesthetic alternatives exist.

## Required brief header

- **Target:** editable repo/project, entry URL and audited routes; stack and current design/tokens.
- **Visual objective:** 2–3 specific adjectives tied to the client's brand, audience and references, not generic "modern/premium." Specify what is distinctive about the current or desired look.
- **Invariants:** approved brand, copy meaning, route/navigation hierarchy, feature set, controls and business behavior; user-locked visuals/design constraints.
- **Baseline:** fixed viewport(s), states, theme, screenshot identifiers, observed defects, and relevant visual-performance observations. If baseline is inaccessible, say so.
- **Implementation plan:** exact targets and file/component scope, priority, dependency order, relevant pass, desired appearance, implementation detail, visual acceptance, verification and risk. Keep concrete edits proportional to the evidence.

## 12 passes

| Pass | Audit and suggested direction | Specific acceptance and guardrails |
|---|---|---|
| 01 — Visual identity & references | Identify the site's category, audience, brand colors, logo, tone, recognizable composition, and any references. Choose a consistent design direction from those constraints. Identify conflicting styles/duplicate design languages. | The result is recognizably the same brand/product. Match the requested reference only where observable and permitted; no unrelated template or copy-paste of protected brand assets. |
| 02 — Composition & hierarchy | Inspect each page's first view and flow: focal point, headings, primary/secondary action emphasis, section sequence, grouping, visual balance and whitespace. Improve density, prominence and rhythm without changing feature priority or hiding useful content. | A quick glance identifies the page purpose and existing main action. Content remains reachable in intended order; no forced scroll, oversized decorative hero or inaccessible controls. |
| 03 — Grid, spacing & proportion | Audit max-width, gutters, section spacing, alignment, baseline rhythm, padding, card ratios, columns and breakpoints. Reuse/extend spacing and sizing tokens to correct conspicuous inconsistencies. | Consistent alignments and intentional spacing at actual viewport sizes; no clipping, accidental gaps, overlapping headings or horizontal scroll. |
| 04 — Typography | Review type scale, font choice/loading, weights, line length, line-height, headings, labels, body, numerical styles and punctuation. Use restrained size/weight contrast and keep content readable. Select only licensed or existing fonts; minimize weights if adding a genuinely justified font. | Hierarchy and line breaks remain readable on mobile/desktop, with long copy and zoom where practical. No truncation of meaningful content, FOUT/FOIT regressions or lost emphasis. |
| 05 — Color, contrast & themes | Audit palette coherence, text/surface contrast, interaction colors, status semantics, saturation, and existing theme support. Use tokenized colors and contextual accents rather than random gradients. | Clear text and interactive states; assess relevant contrast with actual colors, targeting WCAG AA (4.5:1 normal text, 3:1 large text, 3:1 necessary non-text boundaries). Preserve status meaning; do not invent unsupported theme functionality. |
| 06 — Surfaces, depth & materials | Inspect borders, radii, shadow direction/intensity, elevation hierarchy and material choices. Distinguish surfaces and layering with subtle, credible depth. For existing glass/3D, model material response and reflections only when renderer/background support it. | Surfaces are visually ordered and coherent; no noisy glossy borders, muddy transparency, unreadable backdrops, fake depth everywhere or gratuitous blur. |
| 07 — Component craft | Inspect existing buttons, fields, menus, nav, tabs, cards, modals, tables, badges, icons, lists and footers across pages. Harmonize padding, icon geometry/size/stroke, borders/radii, alignment and presentation; preserve interaction and component semantics. | Shared components look consistent unless a purposeful variant is needed. Existing states/actions remain distinct and reachable; no fake click targets or uncontrolled style spill. |
| 08 — Image, illustration & 3D media | Audit cropping, focal points, composition, resolution, aspect ratios, visual consistency, product accuracy and asset rights. Improve from existing/authorized assets; commission original assets only if beneficial. For an existing 3D site, refine real geometry/materials/lighting/shadows/reflections within the existing scene, not a hidden still image. | Correct proportions, believable visual detail when realism is intended, intentional crop at screen sizes, no melted/generated artifacts or unauthorized imagery. Maintain text readability, loading behavior and visual asset budget. |
| 09 — Responsive visual polish | Inspect at representative desktop, tablet and mobile sizes and near existing breakpoints, not just a single screenshot. Refine wrapping, order-preserving visual layouts, margins, image positioning, type sizes, touch affordances and safe areas. | No overflow, overlap, unusable controls, layout jumps or missing content. Preserve the real user path, allow natural scroll, and test at narrow widths and long-text states. |
| 10 — Motion & visual feedback | Audit existing transitions, hover/active/focus states, modal/section timing and any scroll/3D effects. Add only purposeful decorative motion or polish existing visual transitions. Prefer lightweight transform/opacity; use a coherent duration/easing approach. | Existing control response stays immediate and truthful; no delayed actions, hijacked scroll, hover-only controls or gratuitous animation. Existing reduced-motion preference is honored and a restrained alternate treatment is considered. |
| 11 — Visual edge states & consistency | Audit disabled/loading/error/success/empty states, long labels, keyboard focus, menu overlays, z-index, dark/light modes where provided, and secondary screens. Check consistency against the core visual system. | No state is invisible, misleading, clipped, or occluding a required action. Existing messages, semantics and behavior are retained. Existing keyboard focus and accessibility settings remain usable. |
| 12 — Final craft & anti-slop review | Review all changed pages as one product: remove visual noise, repeated filler, unnecessary pill/card stacks, arbitrary badges, awkward icon use, excessive gradients, overbuilt effects, fake photography/details, decorative text and clashing styles. Keep appropriate uniqueness rather than forcing "minimalism". | Matched before/after evidence demonstrates concrete aesthetic gains. The site feels authored, coherent and credible, not a generic AI template; no meaningful visual-performance or functionality regression. |

## Per-pass execution prompt template

Use specific values grounded in the target. Do not paste the table verbatim as the final project prompt.

- **P[01–12] / [real target]:** Route/state and component or source file.
- **Observed issue:** Evidence and visual impact.
- **Target appearance:** What should visibly change, what must remain.
- **Implementation:** Relevant styles/tokens/components/assets and how it fits the current stack. Include sizes, proportions, token relationships, timing or layout rules when those details matter; avoid invented exact values before examining actual design.
- **Priority and dependency:** Must/should/could, and staging dependencies.
- **Acceptance:** Comparable visual state plus a targeted non-regression check. If irrelevant, state N/A and why.

## Validation matrix

Capture the same environment before and after. Example widths may be 390, 768, 1440 CSS pixels; select actual device targets and breakpoints rather than treating these values as universal. Include desktop/mobile home, key inner route and existing opened/active states; test the highest-risk changed component separately. Check focus, real UI interactions and console after relevant changes. Measure asset/transferred size, layout stability, frame rate or load time only if meaningful and measurable; explain environment and limitations. Avoid asserting a 100/100 audit score without actual tool output.

For visual-only tasks, identify out-of-scope UX, SEO, security, or business-flow defects separately as recommendations, not as permission to alter functioning systems.
