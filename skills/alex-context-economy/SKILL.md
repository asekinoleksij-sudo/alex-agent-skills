---
name: alex-context-economy
description: "Limit token and tool consumption on multi-agent coding, graphics, long-lived projects, audits and handoffs without sacrificing the requested result. Use when budget matters or large projects contain prior work."
---

# Context economy

Maximize verified changes per token rather than maximizing model output.

- Start from the latest user decision, project map/AGENTS instructions and relevant compact handoff; identify the exact working version and unchanged boundaries.
- Select one relevant skill per concern; use a dispatcher for overlapping skills. Do not load every installed skill or duplicate audits.
- Navigate by filenames, symbols, diffs and targeted searches. Read only affected files/functions; avoid full repositories, minified bundles, massive logs and repeated screenshots. Use bounded command output and machine-readable summaries. Save a small result artifact instead of dumping raw output.
- Plan one narrow pass with measurable acceptance. Reuse valid existing tests, hashes and screenshots; rerun only affected checks plus a necessary regression. Escalate effort only if evidence requires it and respect the user's chosen model.
- Delegate genuinely independent tasks when requested (distinct files/visual domains) with clear ownership, prerequisites and short expected output. Do not spawn redundant reviewers or duplicate ongoing agent runs. Ask agents for evidence and a precise patch, not exhaustive narrative.
- Keep a verified baseline, maintain a compact handoff: scope, exact paths/commit, changed files, tests, blocker, next step. After a context refresh, read that instead of rediscovering the project.
- Avoid gratuitous render/export/deploy cycles. Stop on evidence-based completion; if a blocker remains, record it and choose a low-risk alternative within scope rather than repeated retries.
- Don't claim a cheaper model or fewer tokens from speculative estimates. Report checks and caveats honestly, in a few lines.
