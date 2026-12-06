# Routine template: bills due within three days

A narrow reminder routine. It does not pay anything. It only flags what is coming due.

## Trigger

- Cadence: daily, or on a bill-due event if that is available
- Window: due dates within the next three days
- Channels: chat, dashboard card, and SMS only if that alert type is pre-approved

## Goal

Make upcoming bills visible early enough to act, without turning the bot into an autopay system.

## Flow

1. Collect bills with due dates in the three-day window.
2. Verify each amount and due date against the original statement or biller source.
3. Post a reminder with the biller name, due date, and whether a payment is already scheduled.
4. Put any payment decision on the dashboard. Do not pay from the routine.

## Rules

- Never pay, schedule, or change a payment without approval.
- If a source cannot be verified, mark the item as unverified.
- Do not include full account numbers. A short biller label is enough.
- Quiet if there is nothing due in the window.

## Done when

Every verified bill in the window has been surfaced, and any payment action is waiting on Approve, Decline, or Snooze.
