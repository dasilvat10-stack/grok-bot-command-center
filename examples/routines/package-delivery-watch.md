# Routine template: package delivery watch

Event-triggered package updates, plus a watcher that removes itself after delivery. This keeps the routine list from filling up with finished orders.

## Trigger

- Source: a shipping or order email in Gmail
- Action: post a short update, and text only if package delivery SMS is pre-approved

## Goal

Tell the operator when a shipment is on the way, delayed, or delivered, then get out of the way.

## Flow

1. Detect a carrier or merchant shipping message.
2. Confirm the current status against the tracking source when it is available.
3. Post a short update in chat (and SMS, if allowed).
4. If the package is not yet delivered, keep a temporary watcher.
5. When delivery is confirmed, send the final update and delete the watcher.

## Rules

- Verify status against the carrier or merchant source. Do not trust the subject line alone.
- Do not include full address lines in the update.
- Self-delete is allowed only after confirmed delivery, and only for that watcher.
- Failed or unclear scans should be reported as unclear, not marked delivered.

## Done when

The operator has the latest status, and a delivered shipment no longer has a living watcher.
