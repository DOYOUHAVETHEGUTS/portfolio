---
title: Tradeline — Approval-Gated AI Trading Agent
slug: trading-agent
track: data-ai
featured: true
order: 7
year: 2026
status: active
role: Designer and product owner
period: 2026 – present
type: AI agent · Trading dashboard · Always-on service
summary: An AI analyst that researches the market and proposes trades against my own risk rules, while I approve or reject every buy from my phone. It now trades real money across two brokers, stocks and crypto, runs a forensic filing check before every stock buy, and keeps deterministic guardrails between the model and the broker.
stack: [Python, Anthropic API (Haiku, Sonnet, Opus), Alpaca API, Robinhood Agentic (MCP, OAuth 2.1), SEC EDGAR (8-K, XBRL), Streamlit, SQLite, pytest, systemd, Tailscale, ntfy, GitHub]
demo: /apps/tradeline/
demo_embed: true
demo_note: "A simulated walk through one trade: submit the prompt, read the analyst's proposals, approve or reject them, then watch the order fill and the exits arm. Fictional tickers and prices; nothing is sent anywhere."
---

## Problem

I wanted an assistant that trades the way I would: inside my risk tolerance, in the
sectors I follow, with a fixed budget it can't exceed. I also wanted to stay the
decision-maker. Fully autonomous trading bots hand an LLM the keys to an account, and
an LLM that reads one stale price can place a confident, wrong order.

So the brief was a split: the model does the reading and the proposing, I do the
approving, and code that doesn't think enforces the limits on both of us.

## Approach

I chose Alpaca over a brokerage with a built-in AI integration because I wanted
control over the whole design: where the approval gate lives, what the model can see,
and what happens after an order fills. It started on paper money and now also runs on
a small live account.

- **The analyst proposes; it can't trade.** It's a Claude tool-use loop that reads the
  portfolio, prices, intraday bars, news and company filings, then ends by submitting a
  list of proposals. It's handed a read-only broker object that has no order methods at
  all, so the separation holds by construction rather than by instruction.
- **Every buy carries an exit plan.** Each proposal includes a take-profit and a
  stop-loss. I can accept the agent's levels with one click or edit them before approving.
- **I approve each buy.** Proposals wait in a queue. Approve sends the order;
  Reject asks for a reason, and the agent reads my reasons on its next run.
- **Guardrails are plain code.** Budget, per-position cap, maximum positions,
  banned symbols, limit price near the last trade, stop distance, a capped crypto sleeve,
  and never selling more than I hold. They run when the agent proposes and again right
  before an order is sent.
- **A written playbook.** The agent is held to named setups (trend pullback, breakout,
  catalyst follow-through, sector rotation, crypto trend), a 10-point entry checklist and
  risk-based sizing: about 1.5% of the budget at risk per trade, a cap on total open
  risk, and a rule for losing streaks. Stops are never widened, move to breakeven at 1R,
  and every trade has a time limit.

![Approval queue on synthetic data: each proposal shows its thesis, exit plan, guardrail warnings, and a button to use the agent's suggested take-profit and stop levels.](/img/trading-agent-approvals.jpg)

## Architecture

```text
  Analyst (Claude)            Guardrails               Executor / order router
  read-only brokers   ──▶     plain Python      ──▶    picks the order type per
  proposes + exit plan        checks, twice            trade, only on my click
  filing check (no LLM)                                         │
          │                                                     ▼
          ▼                                          Alpaca (paper + live)
      SQLite  ◀──────────── worker (systemd) ────▶   Robinhood Agentic (MCP)
  proposals, decisions,     exits, scheduled runs,
  runs, news, deposits      news, recaps, backups
          │
          ▼
  Streamlit dashboard  ──▶  phone / laptop over Tailscale  ·  push via ntfy
```

Each broker runs as its own copy of the app with its own database, and a switch in
the header moves between them. Paper and live are also kept in separate databases, with
a page that compares them on the same scale. The worker is the only process that acts
without me, and it can only sell, only shares I hold, and only to carry out an exit plan
I already approved. A kill switch blocks new buys while leaving those exits on.

## Key features

- **Exit autopilot in two layers.** Whole-share and crypto stops rest at the broker
  good-till-canceled. Fractional shares can only take day stops, so the worker places a
  fresh one each session, and it watches prices every few minutes to take profit at the
  target. Crypto uses stop-limit orders with a market-sell fallback if the price falls
  through the floor.
- **A filing check before every stock buy.** An earnings-quality read of the latest 10-Q
  or 10-K, straight from SEC XBRL data and modeled on how a forensic accountant reads a
  quarterly report. It compares the growth of unbilled revenue, receivables, inventory
  and payables with revenue and costs, and checks cash flow against net income,
  dilution, related-party revenue, gross margin and customer prepayments. Each item is
  marked OK, watch or red flag with a plain-English reason and a link to the filing. It's
  pure arithmetic, so the same filing always gives the same flags. One red flag caps the
  position at half size; two or more means skip it.
- **A facts card for every position.** Tapping a holding shows why I'm in it, how the plan
  is doing (reward-to-risk at entry and now, progress from stop to target, days held
  against plan), recent price behavior, and for stocks the business: valuation, earnings
  dates, and revenue, margin and earnings per share from SEC filings.
- **A daily recap after the close.** Performance, each position against its stop and
  target, what the app did, what's waiting, and what to watch next. An optional "analyst's
  read" walks through it in plain English, written from those facts only, with no new
  numbers and no advice.
- **Honest performance.** Gains are account value minus starting value minus net
  deposits, so adding money never shows up as profit.
- **Memory of its own runs.** The next run starts from short digests of the last few:
  what it said, what it proposed, and what I did with each proposal. Full transcripts
  never go back into the context, which keeps cost flat.
- **A news pool tied to the portfolio.** Headlines for holdings, the watchlist and sector
  ETFs, plus SEC 8-K filings, are scored in one batch call, ranked by relation to the
  portfolio and freshness, and clustered so one story counts once. Keyword search and a
  per-symbol lookup sit on top, and I can pin an article to the next analyst run.
- **Set up with AI.** A short profile interview produces either a temporary strategy
  overlay with an end date or validated changes to the risk profile.
- **Built for the phone.** A dark terminal look with a briefing line, a stat strip,
  position cards and a bottom tab bar, plus push notifications when proposals are
  waiting, an exit fires, or the worker reports an error.

![Dashboard on synthetic data: agent value, cash, deployed capital, positions with their exit plans, sector mix against targets, and the activity log of automatic actions.](/img/trading-agent-dashboard.jpg)

## How it grew

| Version | What changed |
|---|---|
| v1 | Alpaca paper account, approval on every buy, exit plans, guardrails, news pool, scheduled runs |
| v2 | Live money beside paper, crypto, a second broker through Robinhood's official MCP connection, the phone-first redesign, news v2 with SEC 8-K filings, exit fixes found in live use |
| v3 | Deposits kept out of performance, the position facts card, one adapter for every Claude model, news search, the written trading playbook |
| v4 | The forensic filing check and the daily recap |

The second broker connects through Robinhood's official agentic-trading server (MCP),
with OAuth 2.1 sign-in. It exposes 87 tools; banking, transfer and credit tools are
blocked in code and never called. Robinhood's own confirmation step is turned off, so
the app's approval queue is the only gate, and its router picks the order type for each
trade: limit orders for whole shares, market orders behind a price guard for fractional
shares, good-till-canceled limits for crypto, and one-cancels-the-other pairs for exits.
Nothing that connection returns is shown on this page.

## How I worked — from boilerplate to AI

I set the requirements and made the design calls: approval on every buy, a fixed
budget, short-term trading in the sectors I follow, Alpaca for control, exits carried out
automatically, and a private always-on server rather than a public one. I wrote the risk
profile and rules the agent is held to. Most of the code was written with an AI coding
assistant working from those decisions, and I reviewed the final code, iterated, and
cross-checked behavior through live tests (real money) and paper trading.

The project lives in a private GitHub repo with a context file, so any coding agent can
pick it up cold. Tests use fakes throughout and can't reach the real model API by
accident.

The judgment that matters here is where the model is allowed to act. It reads and
proposes. It never holds an object that can place an order.

## Problems worth naming

**The API keys can't be scoped.** Alpaca keys don't come in read-only form, so "the agent
can't trade" couldn't rest on the key. It rests on the code: the analyst only ever receives
a wrapper with no order methods.

**A stop that could sell twice.** The exit monitor read positions before checking whether
the broker stop had already filled, so in a fast drop it would see shares that were
already gone and send a second sell. A test caught it; the monitor now checks orders first.

**Deposits looked like profit.** Adding money made the account look like it was winning.
Performance now takes out net deposits. On Alpaca they're read from the account history.
On the second broker, whose transfer tools are deliberately off-limits, the app spots
jumps in value that price moves don't explain and asks "Was this a deposit?" before
counting them.

**Unprotected and expiring positions.** Positions opened outside the app, and partially
filled orders, had no stop, and day-only stops expired overnight. There's now an "Add exit
plan" form, partial fills start a plan, and whole shares and crypto get good-till-canceled
stops.

**One model broke a feature.** Switching news scoring to Claude Opus 5.5 failed on every
refresh, because it rejects forced tool calls, and the worker kept retrying silently. One
adapter now shapes every model call for Haiku, Sonnet and Opus, and errors show on the page.

**A symbol-format mismatch.** One broker returns crypto quotes as `BTCUSD` but lists pairs
as `BTC-USD`, so every crypto proposal was blocked with "no current price". A test fixture
had used the hyphenated form, which hid the bug. Only 25 coins had been loading, too,
because results came back in pages.

**False halts.** A coin marked halted in any single region was blocked everywhere. Now
only a global halt blocks a trade.

**Two brokers, one rulebook.** One broker allows fractional shares only as market orders,
and stops only on whole shares. So the router picks the order type per trade, behind a
price guard.

**Relevance the model invents.** A scorer asked whether an article matters will happily
say yes. A score now only counts if it names a ticker or sector that's actually in the
portfolio, watchlist or targets; otherwise the code sets it to zero.

![News pool on synthetic headlines: each article scored for relevance to the portfolio, with the holding or sector it affects and a pin-to-next-run button.](/img/trading-agent-news.jpg)

## Results

It runs around the clock on a private server, trading a small live account alongside a
paper one. I'm not publishing performance numbers: the live history is still only weeks
long, which can't separate skill from noise, and the honest measure so far is whether the
proposals match how I'd trade and whether the exits fire when they should. So far it has
performed within expectations, if not exceeded them.

| | Then | Now |
|---|---|---|
| Automated tests | 57 | 181 |
| Brokers | Alpaca paper | Alpaca paper and live, plus Robinhood Agentic (MCP) |
| Assets | Stocks and ETFs | Stocks, ETFs and crypto |
| Code | — | about 8,400 lines of app code and 2,900 lines of tests |
| Claude models | One | Haiku, Sonnet and Opus, picked per job |
| Data sources | Broker prices and news | Plus SEC EDGAR filings and financials |

One number I watch closely: an analyst run costs about three cents, which matters when the
account is small enough that API spend can outweigh returns.

## What I learned

The model was the easy part. The work was in the boundaries around it: what it may see,
what it may do, and what happens when a scheduled job, a broker rule, or a network
quietly doesn't behave the way the code assumed.

Real money surfaced bugs paper trading never did: partial fills, expiring stops and
deposits. The more a broker connection lets an agent do, the more the list of what it may
never touch matters. And the research got better from deterministic checks the model has
to cite, like the filing check, not from a bigger model.

## Next

Done since the first version of this page: going live with a small funded account, and
the playbook written as rules. Options are dropped; the focus stays on stocks, ETFs and
crypto.

- Let the analyst propose exit plans for positions it didn't open
- Tune crypto fees from real fills
- Deliver recaps beyond the dashboard, and finish notification setup
- A sibling project: an eBay listing agent with the same propose, approve and guardrail design
