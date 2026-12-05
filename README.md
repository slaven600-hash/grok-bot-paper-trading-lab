# Grok Bot Paper-Trading Lab

I'm not a developer. I drive for a living. Since Nov 22, 2026 I've used **Grok Bot** as a teammate that runs a set of trading and prediction-market experiments for me around the clock, all with **paper money**, so I can learn what works before risking anything real.

Grok Bot runs 9 scheduled routines that pull live prices and odds, place paper tickets by fixed rules, settle them against real results, and send me short updates I can read between drives.

## What's running

| Experiment | What it tests |
|---|---|
| Polymarket sports head-to-head | Copying a public sports tipster's picks vs. fading them vs. Grok's own "unleashed" moneyline picks |
| BTC 15-minute markets | Several rule variants (A–E, plus shadow variants) betting on short BTC up/down markets |
| Coinbase big-coin books | A buy-the-dip book with 8% stops, compared with simply holding BTC |
| Robinhood stock books | A rules-based stock book and a news-driven book, compared with SPY |

## Snapshot (Dec 5, 2026, paper only, every book started at $100 or $200)

- **Sports, Grok's own moneyline picks:** 4-2, $200 → $200.71
- **Sports, copying the tipster (45¢+ picks):** 1-0, $200 → $217.79
- **Sports, copying every tipster pick:** 11-10, $200 → $186.01
- **Sports, first version of Grok's picks (retired):** 8-14, $200 → $87.78
- **BTC 15-min, best variant (D):** 150-8 all-time, $136.20
- **Coinbase dip book:** $180.88 vs. $169.37 for holding BTC over the same period

## What I've learned so far

- Winning a lot isn't the same as making money. A 90%+ win rate on 90¢ tickets can still lose, because one loss wipes out many small wins.
- Favorites at 60–70¢ need to win more often than the price says just to break even.
- Filters can backfire. One BTC filter blocked trades that would have won 35 out of 39 times.
- Retiring a strategy that isn't working is part of the process. The first version of the sports picks got cut and replaced.
- Paper first. Every idea gets tested here before any real money.

All numbers come from Grok Bot's own ledgers. Nothing here is financial advice, and no real trades are placed by these experiments.
