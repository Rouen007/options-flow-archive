---
name: kev-options-flow-distill
description: Distill Kev / Crazy kev Discord trading thinking into a practical options-flow framework. Use when the user asks to 蒸馏 kev 哥, learn Kev's trading philosophy, interpret Kev/Tuna Discord samples, or apply Kev-style GEX, charm, market-maker inventory, butterfly, condor, spread, short-vol, and intraday SPX/ES flow logic to their own trading.
---

# Kev Options Flow Distill

Use this skill for Kev-style Discord trading research and practical translation into the user's own trading process. The output should be in concise Chinese and should emphasize mechanism, structure choice, risk boundaries, and what the user can do differently.

## Core Workflow

1. Collect or reuse evidence.
   - If the user references a channel, use the Claude REST Discord CLI first, not OpenCLI/DOM scraping:
     `python3 /Users/rouen/.claude/skills/discord/cli.py fetch <channel-alias-or-id> --hours <N> --out /private/tmp/<name>.json`.
     Use OpenCLI/browser/CDP only as a fallback when the REST CLI fails or when visible UI-only content is required.
   - Known useful channels from the first sample:
     - `naigai-main` / `1424190239013863489/1424196494164230228` (`多喝奶盖能米子繁殖` / `交易讨论区`)
     - `flyinghigh-main` / `1412914633978810370/1438565012695420999` (`FlyingHigh's Club` / `交易讨论区`)
     - `flyinghigh-kevin` / `1438693344011227176` (`FlyingHigh's Club` / `kevin-频道`)
   - If local temp files exist, reuse them when the user explicitly says "same data": `/tmp/kev_naigai_discord.json`, `/tmp/kev_feijie_discord.json`.
   - Always record the sampling window and coverage stats before distilling: server/channel, fetch time, message count, oldest/newest timestamp, author counts when available, and whether voice/images/quotes limited interpretation. Append durable notes to `references/sample_windows.md` when the user wants ongoing refinement.
2. Filter high-signal lines.
   - Keep: GEX/charm/dealer hedge, market-maker inventory, SPX/ES flow, option structures, short-vol/range logic, setup/invalidation, risk-control comments.
   - Downweight: jokes, sports betting, reactions, bare links, repeated quote previews, off-topic chat.
   - Mark caveats when messages are voice clips, screenshots, or quoted fragments without full context.
3. Distill into four layers:
   - Market mechanism: who is forced to buy/sell, and why.
   - Trade expression: single-leg, spread, butterfly, condor, iron condor, or no trade.
   - Risk rule: max loss, no leg拆腿, when the setup is invalid.
   - User guidance: what this changes in the user's premarket/intraday checklist.
4. If asked to compare Tuna or another trader, separate confirmed evidence from inference. Do not force a complete philosophy from thin text samples.

## Coverage Log

For ongoing refinement, maintain a compact evidence ledger in `references/sample_windows.md`.

Maintain `references/core-thesis.md` as the local durable record of Kev's distilled options-flow framework. Update it after substantial new evidence only when the evidence changes a reusable mechanism, structure-selection rule, risk rule, or intraday checklist.

Each entry should include:

- `run_date`: local date/time of collection or reuse.
- `source`: server/channel name plus guild/channel IDs.
- `sample_count`: total extracted messages.
- `time_window`: oldest to newest message timestamp, with timezone if known.
- `author_hits`: count of direct/quoted Kev, Tuna, or other target-author messages.
- `limitations`: voice clips not transcribed, screenshots not decoded, quoted messages without full context, shallow fetch, or duplicated rendered snippets.
- `distillation_delta`: what new framework pieces were added or strengthened.

When answering from a logged window, mention the window briefly so the user knows how current and complete the evidence is.

## Kev Framework

Kev's confirmed framework from the initial June 13-14 sample:

- Reads short-term market path through dealer/MM inventory, GEX, charm, and hedge flow.
- Translates option flow into futures pressure: call buying can force MM long ES hedge; put buying can force MM short ES hedge; charm can release hedge into sell/flat pressure.
- Treats GEX/charm as dynamic intraday path logic, not a static bullish/bearish indicator.
- Watches a 1-minute SPX CFD setup: in a one-way move, three increasing-volume same-direction fills can precede a clear move over the next few minutes; he warns it does not work every day.
- Prefers defined-risk option structures when the view is range/volatility rather than pure direction: butterfly, condor, spreads.
- For short-vol ideas, match the structure to the thesis: butterfly/condor for range, naked short options only if the trader fully accepts tail risk.
- Risk rule: do not randomly拆腿 from a butterfly/defined-risk structure; that is where beginners turn limited loss into open-ended risk.

## User-Facing Template

When answering "what guidance does this give me?", use this compact structure:

1. Bottom line: what the trader's framework changes in the user's process.
2. Practical checklist:
   - What am I trading: direction, range, volatility, or dealer-flow reversal?
   - Who is forced to trade: MM/dealer, CTA, real-money, retail chase, or nobody clear?
   - What structure matches the thesis?
   - What observation invalidates it?
3. Concrete application:
   - Before open: identify event risk, expected range, major strikes/gamma zones, and likely 0DTE flow.
   - During session: watch whether new put/call flow changes dealer hedge pressure near key strikes.
   - Entry: only trade when the mechanism and structure are both clear.
   - Exit: take partial profit on structure trades; do not hold defined-risk structures like lottery tickets unless that was the original thesis.
4. Caveat: decision support only; no auto-trading or trade placement.

## Tuna Comparison Guidance

For Tuna samples, look for:

- Day-trading orientation: comments about intraday moves, fast profits/losses, and repeated short-term opportunities.
- Sentiment/positioning attitude: whether he leans contrarian, bearish, or bubble-sensitive.
- Risk language: whether he accepts loss, avoids recommending, or frames trades as personal rather than group calls.
- Evidence strength: if the sample is mostly jokes/voice clips/links, say the philosophy is only partially observable and ask for more text/voice transcript if needed.

Do not overfit Tuna from jokes like "10倍" or "做空美国". Treat those as culture/noise unless paired with actual setup, entry, structure, or risk comments.
