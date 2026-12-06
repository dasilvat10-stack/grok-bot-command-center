# Architecture

This is the working shape of the system, not a formal framework. The main assistant coordinates. Specialist bots stay in their lanes. Routines and channels bring work in. The dashboard is the only path out for anything that sends, spends, or deletes.

## Layers

1. **Operator.** Me, in chat, on the dashboard, or by SMS for a short list of pre-approved alert types.
2. **Main assistant.** Routes work, holds cross-lane context, and refuses to act on send, spend, or delete without approval.
3. **Specialist fleet.** Narrow bots with a charter, a source of truth, and a rule that they return drafts and findings, not finished actions.
4. **Routines and channels.** Time-based and event-based triggers: the weekday briefing, Gmail package watchers, bill reminders, and Google Voice SMS.
5. **Model routing.** Bridge sends simple or private jobs toward local models and heavier reasoning toward the cloud, including Grok.

## How work moves

A trigger or a chat request arrives at the main assistant. The assistant assigns the lane, or handles the request itself if it is small. The specialist bot checks sources, writes a finding or a draft, and posts it to the dashboard with Approve, Decline, and Snooze. If I approve a message, it goes out. If I decline, the draft dies. If I snooze, it comes back later.

SMS is a one-way alert path for the types I already allowed. It is not a back door for new actions.

## Why this shape

I did not want one giant bot that tries to do everything, and I did not want a swarm that can email or pay bills on its own. Specialists keep quality high in each lane. The approval dashboard keeps me in the loop. Verify-against-source keeps the fleet from sounding confident about a number it has not checked.

## What is intentionally not automated

- Sending email, texts, or posts that I have not approved
- Spending money
- Deleting records, routines, or messages unless I asked for that cleanup, or unless a watcher is following a pre-approved self-delete rule after a package is delivered
- Publishing customer, dealer, or household data
