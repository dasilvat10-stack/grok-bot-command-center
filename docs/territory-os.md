# Territory OS

Territory OS is a field-sales territory app I built with AI. It started as a personal tool for running a dealer network in consumer audio, and it is still described here in generic terms only.

This document covers the model, not a customer list and not an employer.

## What it does today

- **Pipeline.** Dealers and accounts live in a working pipeline I can sort, filter, and update.
- **Sheet sync.** A Google Sheet is the working data layer, so updates can move between the spreadsheet and the app.
- **Installable PWA.** The app is hosted on Netlify and can be installed on a phone, which matters when the work is in the field.
- **Tiering and follow-ups.** Accounts can be tiered, and follow-ups are tracked so the next conversation is not left to memory.

## Design choices

I wanted something I would actually use between calls and store visits, not a heavyweight CRM I would abandon. A progressive web app with a spreadsheet backbone was the shortest path to a tool that stays current and works on a phone.

The bot fleet, especially Dealer Desk, can help prep follow-ups and draft outreach. Those drafts still go through the same approval path as everything else. The app does not send on its own.

## Where this is going

This is a plan, not a claim that the work is already done. As I move into national sales leadership, I want to grow Territory OS from a personal tool into a team-wide sales command center: shared pipeline visibility, follow-up discipline, and the same approval-first habits the bot fleet already uses.

Customer names, dealer identities, and company data will stay private. If pieces of the pattern become reusable, they will be documented the same way this repository documents the bot fleet: as a model other people can adapt, not as a data dump.
