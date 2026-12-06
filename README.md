# Grok Bot Command Center

A personal AI operating system built with Grok.

I am a sales leader, not a career software engineer. I built this because I needed something that could actually run a life and a sales territory: bills, travel, packages, fantasy football, prospecting, and dealer follow-ups. The result is a fleet of specialist Grok Bots coordinated by a main assistant, with a dashboard I can trust and guardrails that keep every send, spend, and delete in my hands.

This repository is a public showcase of that system. It describes how the bots are organized, the routines that fire on a schedule or from email, the SMS channel for pre-approved alerts, the field-sales territory app I built with AI, and where the work is going next.

Nothing here is a product launch, and nothing here invents users or revenue. It is a working personal operating system, documented so a reviewer can see what I actually built.

## The fleet

The main assistant is the conductor. It routes work to specialist bots, keeps context across lanes, and surfaces decisions on a dashboard Page. Every item on that dashboard has Approve, Decline, and Snooze. Nothing leaves the system until I act on it.

### Specialist bots

| Bot | What it owns |
| --- | --- |
| **CFO** | Bills, due-date reminders, and budgets. Flags anything due within three days. Never auto-pays. |
| **Fantasy GM** | Fantasy football: waivers, lineup decisions, and weekly prep. |
| **Trip Planner** | Travel research, itineraries, and trip logistics. |
| **Home & Life** | Household follow-ups and day-to-day life admin. |
| **Side Hustle CEO** | Side-business planning and execution support. |
| **Dealer Desk** | A B2B sales-channel assistant for account follow-ups, pipeline notes, and territory prep. |
| **Bridge** | A local-to-cloud LLM router. Simple jobs can go to local models. Heavier reasoning goes to the cloud. |
| **Spam-Call Scrubber** | Data-broker opt-outs and junk-call cleanup. |
| **SEO / AEO** | Search and answer-engine visibility work. |
| **Competitor Mapper** | Competitive landscape tracking. |
| **Outbound Prospecting** | Research and drafts for outbound sales outreach. Sends wait for approval. |

![My bot team, previews blurred](docs/images/bot-team.png)

*My bot team, previews blurred.*

## grok-bridge

The companion open-source tool is [grok-bridge](https://github.com/dasilvat10-stack/grok-bridge), a local/cloud router for Grok. Simple jobs go to local models through Ollama. Heavy ones go to the Grok API. It also exposes an OpenAI-compatible proxy, so existing tools can hook in.

## Routines

These run on a schedule or on an event, then either notify me or clean themselves up.

- **Weekday 7:55 AM briefing.** A morning brief in chat, plus a short SMS copy of the same update.
- **Package delivery texts.** Gmail-triggered notices when a shipment moves or arrives.
- **Order watchers.** Temporary watchers that delete themselves once a package is delivered, so the routine list does not fill up with finished work.
- **Bill reminders.** Alerts for bills due within three days.

Example templates live in [`examples/routines/`](examples/routines/).

## SMS channel

Bots can text me from a dedicated Google Voice number, but only for alert types I have pre-approved:

- Urgent alerts
- Bills due within three days
- A short version of the weekday morning briefing
- Package delivery updates
- Reminders I explicitly asked to set

Everything else stays in chat or on the dashboard. The number itself is not published here.

## Guardrails

Trust is the product. The fleet is useful only if it cannot act behind my back.

- **Human-in-the-loop.** Any send, spend, or delete waits for my approval.
- **Draft cards.** Outbound messages are written as drafts I can edit, approve, or kill.
- **Verify against source.** Claims about money, dates, tracking, or account status have to be checked against the original source before they are treated as fact.
- **Usage tuning.** I pause and merge routines when cost creeps up, so the system stays lean.

The full rule set is in [`docs/guardrails.md`](docs/guardrails.md). Prompt patterns for specialist bots and the dashboard are in [`examples/`](examples/).

## Territory OS

Alongside the bot fleet, I built a field-sales territory app with AI. It is a personal tool for running a dealer network in consumer audio:

- Dealer and account pipeline
- Google Sheet sync as the working data layer
- An installable progressive web app, hosted on Netlify
- Account tiering and follow-up tracking

The app is described here only in generic terms. Customer names, dealer lists, and company data stay private. More detail is in [`docs/territory-os.md`](docs/territory-os.md).

## Architecture

```mermaid
flowchart TB
  subgraph Human["Operator"]
    Chat[Chat]
    Dash["Dashboard Page\nApprove / Decline / Snooze"]
    SMS[Pre-approved SMS]
  end

  Main[Main assistant]

  subgraph Fleet["Specialist fleet"]
    CFO[CFO]
    Fantasy[Fantasy GM]
    Trip[Trip Planner]
    Home[Home and Life]
    Side[Side Hustle CEO]
    Dealer[Dealer Desk]
    Bridge[Bridge]
    Scrub[Spam-Call Scrubber]
    SEO[SEO / AEO]
    Comp[Competitor Mapper]
    Out[Outbound Prospecting]
  end

  subgraph Triggers["Routines and channels"]
    Brief[Weekday 7:55 AM briefing]
    Pack[Gmail package watchers]
    Bills[Bill reminders]
    GV[Google Voice SMS]
  end

  subgraph Models["Model routing"]
    Local[Local models]
    Cloud[Cloud models including Grok]
  end

  Chat --> Main
  Dash --> Main
  Brief --> Main
  Pack --> Main
  Bills --> Main
  Main --> Fleet
  Main --> Dash
  Main --> SMS
  GV --> SMS
  Bridge --> Local
  Bridge --> Cloud
```

Bridge is the routing layer inside the fleet. The main assistant still owns coordination, memory, and the approval loop. A longer walkthrough is in [`docs/architecture.md`](docs/architecture.md).

## Roadmap: where this is going

These are plans, not shipped work. I am writing them down because the point of this system is to keep growing it, not to freeze it as a demo.

### A 2027 home AI server

I plan to stand up a home AI server running Home Assistant, and bring the assistant fleet and smart-home control in-house. The goal is family data privacy. Household context should live on hardware I control, not only in the cloud.

### Hybrid local plus cloud routing

Bridge already routes simple jobs to local models and heavier ones to the cloud. Next I want to run open-weight models locally on a Mac mini M4 and a Razer laptop GPU, and use Grok as the cloud brain through the Grok API. Cheap or private work stays local. Hard reasoning goes to Grok.

### A team sales command center

The territory app started as a personal tool. As I move into national sales leadership, I want to grow it into a team-wide sales command center: shared pipeline visibility, follow-up discipline, and the same approval-first habits the bot fleet already uses. No company names here. The pattern is what matters.

### Open templates

I want to package the fleet patterns (guardrails, routines, the SMS channel, and the approval dashboard) as reusable open templates other people can fork. This repository is the start of that.

### AI solutions and sales enablement

I am exploring AI solutions and sales-enablement work: taking what I learned building this operating system and helping other sales teams put the same kind of system to work.

## What's next with Grok

Grok is already the coordination layer for the fleet. The next step is tighter Grok API integration: routing the hardest jobs through Grok on purpose, and keeping local models in the loop for work that does not need a cloud brain. If you are reviewing this for Grok for Builders, that is the arc I want to build on: a sales leader who already runs a real personal AI operating system on Grok, and who wants to take it further with official API access, local-plus-cloud routing, and templates other builders can reuse.

## License

MIT. See [LICENSE](LICENSE).
