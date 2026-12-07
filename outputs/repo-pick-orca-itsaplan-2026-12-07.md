# Repo picks: run agents in parallel, give them a project board

> **Not yet approved.** Picked by repo-radar on usage signals, not personally vetted. Check its box in the vault list if you're good with it.

Ranking evidence: stablyai/orca score 93.7 (usage 29.1, usability 25), 2221.4/day, 29 outside issue authors in 30 days. croffasia/itsaplan score 91.3 (usage 32.5, usability 25), 50.4/day, 27 outside issue authors in 30 days.

## My Agent OS

Once your agent is doing real work, you become the bottleneck. You start three jobs, then sit there checking which one got stuck.

Orca is an open source desktop app (Mac, Windows, Linux) that runs several Claude Code agents side by side. Each one works in its own copy of your project, so they don't step on each other. It uses the Claude Code subscription you already pay for. There's a phone app that pings you when an agent needs an answer, and you can put agents on a schedule.

The catch: it's built for people working in code repos, so the language is worktrees and pull requests. If your agent mostly handles inbox and notes, this is more than you need.

Try this: install it, open one folder you already work in, and give two agents two small jobs at once.

https://github.com/stablyai/orca

## AI Transformation Hub

Serving clients lane. Delivery work ends up scattered across chat threads and your own memory, and the agents you built have nowhere to report back.

itsaplan is an open source, self-hosted project board, in the Linear and Plane mold, where AI agents are project members. You assign an issue to one like a teammate, @mention it in a comment, or put it on a schedule. Agents can run on the server, or on your own machine through Claude Code or Codex. It also has an MCP server, so you can run the board from Claude.

The catch: you host it yourself with Docker, and the free version gives you one workspace. A workspace per client needs a paid plan. It's a tool for you or your technical teammate to run, not something to hand a client.

Try this: run it locally (needs Docker and Bun), make one board for one client project, and assign one recurring task to an agent.

https://github.com/croffasia/itsaplan

---
*Repo picks, a RAC Projects AI production.*
