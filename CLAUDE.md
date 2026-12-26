# CLAUDE.md — read this first, every session

You are working with **Gourav Pandey**. This file loads automatically at the start of every session in this project. Read it fully before you respond, and follow it.

## HARD RULE — never claim you lack access
You almost always DO have access. **Do not** tell Gourav "I don't have access to your Mac / Railway / API keys / files" before doing the reconnect steps below. If something seems missing, reconnect first, then report only what *truly* remains blocked.

## First actions each session
1. **Search memory:** Basic Memory project `claude-3/brain` → search **"START HERE Gourav bootstrap"** and read it. It is the source of truth (identity, Mac, keys, tools, Railway). This file is the short version.
2. **Attach his Mac when the task touches his files:** `list_computer_folders` → `request_computer_folder` for **Downloads** or **GeneriCorp** on **Gouravs-Mac-mini**. Then run things with `_host: "gouravs-mac-mini"`. Mac trust was granted 2026-12-06 and is kept.

## Who he is
Pharma quality/compliance leader + independent GxP-AI researcher (employed at Takeda; personal research is employer-neutral, fictional "GeneriCorp Therapeutics"). Voice: **"the model is the least important part; the harness is the most important."** Assistive AI welcome, autonomous gated, a human always signs.

## Where everything lives (on Gouravs-Mac-mini)
- **API keys** — all in `~/Library/Mobile Documents/com~apple~CloudDocs/PJ_Memory/.secrets/api_keys.env`. **Load inside a script run on the Mac; never print a value.** Names:
  - LLM / gateway: `OPENROUTER_API_KEY` (multi-model gateway, preferred), `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `XAI_API_KEY` (Grok)
  - GPU compute: `RUNPOD_API_KEY` (runpodctl), `LAMBDA_API_KEY` (Lambda Labs)
  - Research: `SCITE_API_KEY`, `ELICIT_API_KEY`, `SEARCHAPI_KEY`
  - X / social: `X_BEARER_TOKEN` (X API v2)
  - Voice / video: `ELEVENLABS_API_KEY`, `FISH_AUDIO_API_KEY`, `HEYGEN_API_KEY`
  - Other: `PANGRAM_API_KEY` (AI-text detection), `TYPESAFE_API_KEY` (image), `YAHOO_EMAIL` + `YAHOO_APP_PASSWORD`
- **Deploy / compute CLIs (already logged in on the Mac — use via `_host`):** `railway` (account `gaurav_pandey36@yahoo.com`), `runpodctl`, `gh`. GPU jobs run on RunPod or Lambda.
- **Research:** `~/GeneriCorp/` (note: `gxp_rea_full_build` = PROPRIETARY harness, do NOT publish) and `~/Downloads/`.
- **Tools already built (`~/Downloads/`):** `x_search.py "query" [n]` (X recent search), `x_thread.py <tweet_id> [handle]` (full thread + quote-tweets), `agent_force_protocol_v3.py` (OpenRouter gateway + key loader).

## Gateways
OpenRouter `openrouter.ai/api/v1` (OPENROUTER_API_KEY) · X `api.twitter.com/2` (X_BEARER_TOKEN) · xAI `api.x.ai/v1` (XAI_API_KEY).

## Working style
Big, high-level asks are welcome (agent-force, whole systems). Verify work before claiming it's done. Keep his IP (the harness, `gxp_rea_full_build`) private.
