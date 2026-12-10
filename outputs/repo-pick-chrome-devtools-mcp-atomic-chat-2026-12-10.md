# Repo picks: Let your agent see the page, keep client data off the cloud

> **Not yet approved.** Picked by repo-radar on usage signals, not personally vetted. Check its box in the vault list if you're good with it.

Ranking evidence: ChromeDevTools/chrome-devtools-mcp score 90.4 (usage 30.7, usability 25), 419.9/day, 29 outside issue authors in 30 days. AtomicBot-ai/Atomic-Chat score 93.7 (usage 32.3, usability 25), 74.3/day, 22 outside issue authors in 30 days.

## My Agent OS

Your agent can write you a web page, but it can't see what that page looks like in a real browser. So you end up copying error messages back to it by hand.

Chrome DevTools MCP lets your agent drive a real Chrome window. It can open your site, click through it, read the console errors, check the network requests, take a screenshot and record a speed trace. You say "find out why my booking page is slow" and it goes and looks.

The catch: you need Node and Chrome installed, and anything open in that browser is visible to your agent. Don't point it at a window where you're logged into your bank. Google also collects usage statistics by default, and the README shows a flag to turn that off.

Try this: add it to your MCP settings, then ask your agent to check the performance of your own website.

https://github.com/ChromeDevTools/chrome-devtools-mcp

## AI Transformation Hub

This one is for the serving-clients side of your practice. A client wants AI on their documents, but their policy says nothing leaves their machines. That's where a lot of these conversations stall.

Atomic Chat is a desktop app that runs open models on the laptop itself. It also runs a local server that speaks the same language as the OpenAI API, so tools built for OpenAI can point at it by changing one address. You can add cloud keys later if you want them.

The catch: local models are smaller than the paid cloud ones. The README says 16GB of RAM for a 7B model and 32GB for a 13B one. Expect it to be better at summarizing and drafting than at hard reasoning. Installing it on your own laptop is easy; rolling it out across a client's machines is a job for whoever on your team handles IT.

Try this: install it, load a small model, and summarize a sample document, so you can answer "can this stay on our machines" from experience.

https://github.com/AtomicBot-ai/Atomic-Chat

---
*Repo picks, a RAC Projects AI production.*
