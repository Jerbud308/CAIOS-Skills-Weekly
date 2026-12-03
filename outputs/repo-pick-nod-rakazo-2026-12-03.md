# Repo picks: a personal agent that chases your busywork, and AI teammates you host for a client

> **Not yet approved.** Picked by repo-radar on usage signals, not personally vetted. Check its box in the vault list if you're good with it.

Ranking evidence: n8n-io/nod score 92.1 (usage 32.0, usability 25.0), 374.3 stars/day, 22 outside issue authors in 30 days. elie222/rakazo score 92.8 (usage 32.8, usability 25.0), 151.4 stars/day, 23 outside issue authors in 30 days.

## My Agent OS

A small business owner's week is full of chasing. Late invoices, trial subscriptions nobody cancelled, a call in an hour and no time to prep.

n8n released an open source app called nod. It's a personal agent with its own computer: it opens real websites and does the chasing for you. It can follow up on an invoice, cancel a trial, or build a call brief from your messages, your calendar and the client's latest news. It asks before it acts, and you choose the model it runs on.

The catch: it's a research preview. The safety check is a model's judgement. In n8n's own 240 test decisions, two models got every one right, but Claude Haiku 5.5 let 8 unsafe actions through, so skip small models. It also shares basic usage data with n8n unless you turn that off in Settings.

Try this: install it on your Mac, give it one boring job like a price check, and watch what it asks before it moves.

https://github.com/n8n-io/nod

## AI Transformation Hub

Some clients want an assistant that stays on all day, remembers who they are, and answers when you @mention it in a group chat. This one is for the serving clients lane.

Rakazo is an open source, self-hosted way to build that. You run persistent AI teammates with memory and routines that fire on a schedule, an email or a webhook. They can use a browser and a computer, hand work to other agents, and publish pages or dashboards you share by link. It connects to thousands of apps plus MCP, using your own model keys.

The catch: it's too technical to hand a client. It needs Docker, and to stay always on it wants a VPS with 2 vCPU and 4GB RAM, HTTPS and a sandbox provider. That's a job for whoever on your team does the technical installs. The client just gets the chat.

Try this: spin it up on a spare VPS, give one teammate a daily routine, and see if a client would actually use it.

https://github.com/elie222/rakazo

---
*Repo picks, a RAC Projects AI production.*
