# Repo picks: hand your agent a video job, and keep client calls on your own machine

> **Not yet approved.** Picked by repo-radar on usage signals, not personally vetted. Check its box in the vault list if you're good with it.

Ranking evidence: nexu-io/openmotion ranked #5 (score 92.6, 18 outside issue authors in 30 days, fits My Agent OS); debpalash/VoiceStudio ranked #13 (score 91.4, 33 outside issue authors in 30 days, fits AI Transformation Hub). 561 eligible repos, 2026-11-30.

## My Agent OS

If you already have an agent running, here's a job to hand it: take a video you like and rebuild it with your own branding.

OpenMotion takes a reference video or a social link. Your agent rebuilds the shots with your brand kit and your copy, you adjust the timing in a studio view, and it exports an MP4 sized for Reels, Shorts or TikTok.

The catch: the tool is free, but you bring your own agent and your own API keys, so the image, video, music and voice models bill per use on your account. It also connects through a hosted service you sign into, so plan on some setup time. Only recreate videos you have the right to reuse.

Try this: add the skill, then tell your agent to connect OpenMotion and make a 15 second clip from a reference you own.

https://github.com/nexu-io/openmotion

## AI Transformation Hub

This one is for the serving clients lane: discovery calls and client recordings you'd rather not upload to a cloud transcription service.

VoiceStudio is a desktop app that runs on your own machine. It transcribes recordings locally, has a floating dictation widget, and can narrate text or dub video. There's also a local API and MCP, so an agent can call it from a workflow.

The catch: the app is free under AGPL-3.0, but the default voice model is non-commercial (CC-BY-NC). Check each model's licence in the Model Manager before you use it on paid client work. Pro adds a commercial licence for the code, not for the model weights. On Mac you need Apple Silicon.

Try this: run one past call recording through the local transcription and compare it to your usual tool.

https://github.com/debpalash/VoiceStudio

---
*Repo picks, a RAC Projects AI production.*
