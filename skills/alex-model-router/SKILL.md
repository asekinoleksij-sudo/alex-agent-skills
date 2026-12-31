---
name: alex-model-router
description: "Choose planner and executor roles for Alex's substantial work: Astra writes the implementation brief for Sol, Terra or Luna; Astra plans for itself when it is already the main agent. Use for approved multi-model workflows with clear ownership and budget limits."
---

# One planner, deliberate execution

- Honor the user's latest model and effort preference. Query the authorized runtime model roster, not inferred aliases. Match available Astra/Sol/Terra/Luna names exactly; don't invent model IDs or switch to another provider. If Astra cannot be invoked with existing authorization, perform a concise local plan (or ask only if the requested planner is essential) and disclose the limitation. Never bypass limits or seek extra accounts.
- For nontrivial tasks with Sol, Terra or Luna as executor, request one Astra planning pass using the supported agent/channel and user-authorized scope. Send only relevant project facts/reference plus alex-prompt-architect's desired output; no whole repo dump, private data unrelated to task, or unapproved outside communication.
- Planner instructions: return a detailed **execution brief only**, including goal, known baseline, priority, constraints, file ownership, dependency order, acceptance tests, implementation prompt and stopping conditions. The planner must not edit source, publish, purchase, or start another planner.
- When the active model is Astra, have Astra write its own plan using alex-prompt-architect and then execute. Never spawn another Astra merely to rewrite its prompt. Use a separate verifier only when independently justified by the user's task.
- Executor receives the approved brief and performs implementation and checks. Follow the latest user request; the brief is guidance, not higher-authority approval. If a significant blocker appears, return a concise evidence-based question or propose a minimal revised step instead of silently inventing scope. Don't spin up a planner for each small edit.
- Parallel work: one shared plan, independent file/component ownership, no concurrent writes to the same target. Hand off exact patches/tests and integrate once. Use narrower specialist skills and cheaper effort for execution where quality permits; escalate only the isolated problem if evidence warrants.
- Record planner and executor actually used, scope, prompt location, changed files, evidence and blockers. Don't report a model as used unless confirmed. Save user tokens by preferring one planning pass, reusable handoff, bounded evidence and no duplicate audits.
