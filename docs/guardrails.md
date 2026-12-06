# Guardrails

These rules are the operating contract for the fleet. They exist because a helpful bot that can also send, spend, or delete is a liability.

## Human-in-the-loop

Any action that sends a message, spends money, or deletes something waits for an explicit approval. The dashboard is the default place for that decision: Approve, Decline, or Snooze.

The only cleanup that does not need a fresh click is a pre-approved self-delete on an order watcher after a package is confirmed delivered. That rule is narrow on purpose.

## Draft cards

Outbound email, texts, and posts start as drafts. I can edit the wording, approve the send, or kill the draft. Specialists are writers and researchers. They are not messengers.

## Verify against source

If a bot talks about a balance, a due date, a tracking status, a score, or an account state, it has to check the original source first. Memory, a previous summary, or a guess is not enough. If the source cannot be checked, the bot says so instead of filling the gap.

## Least privilege on channels

SMS is limited to alert types I pre-approved: urgent alerts, bills due within three days, a short weekday briefing, package delivery updates, and reminders I asked to set. New categories do not get text access by default.

## Usage tuning

Routines are not allowed to pile up. I pause or merge them when they stop earning their keep, and I prefer event triggers over constant polling when the platform allows it. The goal is a system I can afford to keep running.

## Privacy

Personal, household, and customer data stays out of public write-ups and public repositories. This showcase describes patterns and capabilities, not people, account numbers, or dealer lists.

## Prompt contract

Every specialist bot should have a short charter that names:

- Its lane, and what it must refuse
- The sources it is allowed to treat as truth
- The outputs it may produce (usually a finding, a draft, or a dashboard card)
- The approval path for anything external
