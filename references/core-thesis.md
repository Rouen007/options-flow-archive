# Kev Core Thesis

Last updated: 2026-07-18

This file is the local durable record for Kev / Crazy Kev options-flow distillation. It should be updated after substantial "蒸馏 Kev" work when new evidence changes the framework.

## Current Status

Initial durable model from prior samples: Kev reads short-term market path through dealer/MM inventory, GEX, charm, hedge flow, and defined-risk option structures. This file should be refined only from sampled Discord evidence and explicit coverage windows.

## Durable Model

- Translate options flow into futures pressure: call/put demand changes dealer hedge behavior.
- Treat GEX and charm as dynamic path logic, not static bullish/bearish labels.
- Match structure to thesis: direction, range, volatility, or dealer-flow reversal.
- Prefer defined-risk structures when the thesis is range/volatility.
- Do not randomly拆腿 defined-risk structures; that turns limited risk into open-ended exposure.
- Extend the same flow logic from SPX/ES into single names when short-DTE option premium, volume/OI, and large orders are meaningful.
- Treat the first half hour as unstable for gamma confirmation; wait for GEX/price behavior to settle before forcing directional reads.
- Low intraday vol can make the close more explosive if GEX shifts or a late setup appears.
- For 0DTE structures, prefer staged construction when possible: one side first, then complete the opposite side after price confirms.
- Use trade journaling and LLM-assisted review to measure win rate, short-vol results, and weak time windows instead of relying on memory.
- Treat recurring intraday timing anchors as regime-dependent rather than fixed. If event/geopolitical conditions change, the reversal window may shift; wait for price displacement and test the new timing instead of forcing the old timestamp.
- Net hedging pressure matters more than a single call/put print: a new call position above can be offset by dealer hedging and make the next rally weaker, while rising monthly hedging pressure can support an upside test.
- When a timing-based reversal is far from the expected price anchor and IV is unattractive, a small single-leg option can be preferable to a butterfly at similar cost; this is a conditional structure choice, not a general rejection of defined-risk spreads.
- Early 5-minute candles can create false signals; require follow-through before treating a microstructure signal as valid.

## Latest Additions From 2026-07-10 Refresh

- Single-name flow: Kev explicitly watches AMD-style put/call large-order activity when short-DTE vol/OI and premium are high.
- Individual-stock GEX: Kev built or used a tool to track GEX for fixed tickers with live options API updates.
- Gamma timing: Kev notes the first half hour can be too early because gamma is not stable yet.
- Tail-end behavior: Kev links low day vol and flashing lower GEX to stronger tail-end/closing action.
- Structure math: Kev discusses iron fly pricing, short center strikes, wing selection, and staged bear/bull construction.

## Latest Additions From 2026-07-18 Refresh

- Kev references monthly hedging pressure as a source of support and watches when hedging pressure shifts upward.
- The 13:24-style reversal window is adaptive: after recent event/geopolitical changes, he suggested testing 13:55 instead and waiting for price to move farther from the anchor.
- If the timing anchor and price are sufficiently separated, he may use a single-leg option rather than a butterfly when the cost is similar and the payoff is more asymmetric.
- Above-price call flow can be absorbed/offset by hedging, reducing the strength of a follow-on rally; this reinforces reading net flow rather than counting calls in isolation.
- He remains skeptical of low-IV butterflies and of early 5-minute signals that do not receive follow-through.

## Update Rules

- Record sample window before changing the thesis.
- Separate confirmed Kev evidence from inference.
- Preserve practical rules, not jokes or isolated trade boasts.
- Move transient 0DTE levels to the answer unless they become reusable process.
