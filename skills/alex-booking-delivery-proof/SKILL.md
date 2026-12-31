---
name: alex-booking-delivery-proof
description: "Prove end-to-end delivery of client booking/contact forms into a test Telegram notification group and optional CRM; diagnose silent failures, retry behavior and duplicate bookings without touching live customer data."
---

# Booking delivery proof

- Trace actual route: form submit -> validated request -> persistence -> event/outbox -> notification API -> test destination -> admin acknowledgement. Identify authoritative record and exact test environment. Never claim success just because the HTTP call returned 200.
- Generate a unique synthetic request ID, use explicitly synthetic contact data and clearly marked TEST payload, approved test bot/group only. Avoid real customer messages, credentials, production mutation, or duplicate submissions. Redact tokens and personal details in logs.
- Observe response, request ID, database record (if in scope), delivery status and visible test-group message. Correlate all layers by the exact synthetic ID; record timestamps in the same time zone. If one layer fails, inspect that boundary before retrying.
- Test a transient provider failure using mock/sandbox, network interruption and duplicate event replay. Ensure retry keys and idempotency prevent duplicate notifications and bookings. Distinguish accepted, pending, retrying, delivered and failed. Verify failure surfaces in a safe admin view.
- If a provider does not support a reliable delivery receipt, report visible evidence separately from server acknowledgement. Never use user consent to blast notices or reroute to a real group.
- Final proof: one trace table, synthetic request ID, exact destination test label, observed result, one screenshot with secrets hidden if useful, and clear distinction between mock and actual integration. Only publish/deploy on explicit scope and verified test success.
