# NSE Research

**A research and paper-trading platform for Indian stocks that has to prove its ideas before it trusts them.**

I designed and built it end to end: market data, strategy testing, a paper-trading ledger, an AI research desk and the React dashboard on top.

> [!NOTE]
> The code is private. This page explains what I built and how it works.

![Market overview: how many of 100 large stocks rose through the day, with the biggest gainers and losers](images/market-pulse.png)

## The idea

Most trading projects start with a strategy and look for proof. This one starts with doubt. Every strategy has its rules fixed in advance, then has to beat random entries after costs.

My first two strategies failed that test. The platform rejected them, and it won't show them as trade ideas. I count that as the system working.

## How it works

```mermaid
flowchart TB
    A[Market data<br/>and news] --> B[Calculations<br/>plain, tested code]
    B --> C[Evidence pack<br/>every number has a source]
    C --> D[AI analysts<br/>bull, bear, risk]
    D --> E{Verifier}
    E -->|every number cited| F[Research report]
    E -->|number without a source| G[Rejected]
    B --> H[Strategy tests<br/>rules fixed first]
    H --> I[Risk checks]
    I --> J[Paper ledger]
```

## What it does

- **Morning news:** matches overnight headlines to stocks, and shows how similar news moved prices before.
- **Stock research:** AI analysts argue the bull and bear case, using only the evidence they're given.
- **Discovery:** ranks candidates each week, locks the list, then scores it later against the market.
- **Strategy testing:** records every experiment, including the failures.
- **Paper trading:** simulates fills, broker charges and slippage, with risk limits and a kill switch.
- **Dashboard:** live prices, charts, research and system health in one React app.

## A closer look

**Where the money went:** each box is a stock, sized by the value traded and coloured by the day's move.

![Map of 100 large Indian stocks grouped by sector](images/sector-map.png)

**One stock in detail:** price history, indicators and key numbers, each labelled with its source and date.

![Stock page with a one-year price chart and key numbers](images/stock-page.png)

## Decisions I'm proud of

**AI never supplies a number.** Code calculates every figure. The AI explains them and has to cite its source, or a verifier rejects the claim.

**It can't see the future.** Every data request carries a date, and nothing after that date comes back. This avoids one of the most common ways backtests fool people.

**It can't place a real order.** Only paper mode exists, and a test fails if real order code ever appears.

**Missing data stays missing.** If a source fails, the platform says so. It never fills the gap with a guess.

**History can't be rewritten.** The database itself blocks changes to past fills, cash entries and decisions.

## Built with

| | |
|---|---|
| **Backend** | Python, FastAPI, SQLite, pandas |
| **Frontend** | React, TypeScript, TanStack Query, Lightweight Charts |
| **AI** | Claude, DeepSeek and Nemotron models, MCP tools, LightGBM |
| **Quality** | 2,300+ automated tests that run offline |

## Credits

The AI desk's structure follows the [TradingAgents](https://github.com/TauricResearch/TradingAgents) paper, with my own prompts and code. Two analysis methods are adapted from [financial-sentiment-event-study](https://github.com/Gamerater/financial-sentiment-event-study) and [day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill), both MIT licensed.

---

Want a walkthrough? Reach me on [LinkedIn](https://linkedin.com/in/theakhileshnanda).

<sub>A personal research project using simulated money. It is not investment advice, and I make no claim that it is profitable.</sub>
