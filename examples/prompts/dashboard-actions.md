# Prompt template: dashboard actions

The dashboard Page is the control surface for the fleet. Every item that can send, spend, or delete should land here before it happens.

## Card shape

Each card should include:

- **Bot.** Which specialist opened the item.
- **Action type.** Send, spend, delete, or decide.
- **Summary.** One or two lines that a busy person can judge quickly.
- **Source.** What was checked, or a clear note that it could not be checked.
- **Draft.** The exact message or action that will run if approved.
- **Actions.** Approve, Decline, and Snooze.

## Button behavior

- **Approve.** Run only the drafted action. Do not tack on extras.
- **Decline.** Kill the draft and record that it was declined.
- **Snooze.** Hide the item and bring it back at the snooze time, still unsent.

## Rules

- No silent defaults. If the operator has not pressed a button, nothing external happens.
- Snooze is not approval.
- If the source has changed since the card was written, refresh and verify before executing an approval.
- Keep cards grouped by bot so a reviewer can scan one lane at a time.
