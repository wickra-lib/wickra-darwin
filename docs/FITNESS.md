# Fitness

Fitness reduces one backtest — the equity curve a genome produces when run through
`wickra-backtest` over the universe — to a single `f64` the search maximises.

## Objectives

`Fitness` is chosen by the `fitness` field of the `EvolveSpec`:

| Variant  | JSON     | Rewards |
|----------|----------|---------|
| `Sharpe` | `sharpe` | risk-adjusted return — mean return over its standard deviation. Punishes volatile equity even when total PnL is high. |
| `Pnl`    | `pnl`    | raw terminal profit and loss. Simple, but blind to drawdown and volatility. |
| `Calmar` | `calmar` | return over maximum drawdown — favours strategies that grow without deep valleys. |

All three are **maximised**: a higher score ranks a genome higher.

## The `NEG_INFINITY` floor

A genome is scored on each symbol by itself, and its fitness is the mean of the finite
scores. A symbol gives none if the engine refuses to run the genome on it, and with
`calmar` if the genome gains there without a single drawdown, because return over zero is
infinite. Without a score from any symbol the fitness is `f64::NEG_INFINITY`: the genome
sorts to the bottom and never enters the hall of fame.

A genome that never trades is not among them. Its equity is flat, and the engine gives a
flat curve a Sharpe, a PnL and a Calmar of 0, so it ranks above every losing genome (see
[EVOLUTION.md](EVOLUTION.md#degenerate-case-a-search-in-which-nothing-trades)).

## Choosing an objective

- **`pnl`** for a first pass, or when you will post-filter on risk yourself.
- **`sharpe`** when consistency matters more than headline return — the usual
  default for strategy search.
- **`calmar`** when survivable drawdown is the binding constraint (leverage, margin).

Because fitness only ranks genomes, switching the objective changes *which*
strategies win but not the determinism of the run: the same seed with the same
objective always yields the same report.

## A caveat that is not a bug

Optimising any of these objectives over historical data **overfits by default**.
A high in-sample Sharpe is not evidence of out-of-sample edge. Treat the hall of
fame as hypotheses to validate on held-out data, never as deployable strategies.

## See also

- [EVOLUTION.md](EVOLUTION.md) — where scoring sits in the loop.
- [GENOME.md](GENOME.md) — what is being scored.
