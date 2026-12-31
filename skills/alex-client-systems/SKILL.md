---
name: alex-client-systems
description: "Build or repair simple client booking, contact and order workflows connecting websites, Telegram bots and CRMs. Use for shared-state integration and test requests; not for personal chat or unapproved real messaging."
---

# Client systems

Design the business flow from the perspective of a nontechnical admin and visitor.

- Establish scope: what the client actually requested versus optional products; what counts as a successful test. Keep UI defaults simple and avoid requiring unnecessary form fields.
- Trace one canonical record from the form through backend storage and notifications. Use the existing source of truth when present; don't create a second divergent database. Preserve identifiers, time zone, status, price/capacity assumptions, and idempotency keys.
- For a test, isolate a test database/group or sandbox recipient and unmistakably label the entry TEST/DEMO. Do not create a real booking, share a customer record, notify a production contact, or change production routing without authorization.
- Build clear validation, failure handling, editing, duplicate prevention and a confirmed result. Log safe identifiers and status, not secrets or personal content.
- Verify actual end-to-end flow with one synthetic request: client input -> canonical persisted record -> correct bot destination -> CRM view if in scope. Inspect the actual delivered message and its matching record, rather than treating a successful HTTP response as delivery.
- Test invalid input, duplicate submission, retry behavior, and one realistic mobile path. Record missing integration gates explicitly.
- Deliver a short handoff distinguishing demo, production, unresolved access and rollback. Don't expand into CRM or redesign if the client only approved a small workflow.
