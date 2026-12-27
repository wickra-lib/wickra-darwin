# Documentation

What a search does between the seed and the winner. To install a package and run a first
one, go to [darwin.wickra.org](https://darwin.wickra.org).

| Page | What it answers |
|------|-----------------|
| [GENOME.md](GENOME.md) | What a genome is: genes, rules, and the `StrategySpec` it becomes |
| [EVOLUTION.md](EVOLUTION.md) | The loop: seeding, selection, mutation, crossover, elitism |
| [FITNESS.md](FITNESS.md) | Which metric of a backtest is maximised, and what each one rewards |
| [DETERMINISM.md](DETERMINISM.md) | Why the same seed yields the same winner, in every language |
| [ARCHITECTURE.md](ARCHITECTURE.md) | The modules of the core, and the four commands a `Darwin` takes |
| [Cookbook.md](Cookbook.md) | Worked searches |

How a candidate's orders are filled is the business of
[wickra-backtest](https://github.com/wickra-lib/wickra-backtest), and what an indicator
computes is on its page at [docs.wickra.org](https://docs.wickra.org/Indicators-Overview).
The crates and bindings are laid out in [`../ARCHITECTURE.md`](../ARCHITECTURE.md), the
measured figures in [`../BENCHMARKS.md`](../BENCHMARKS.md).

## Editing the docs

The order in which random numbers are drawn is part of what `EVOLUTION.md` and `GENOME.md`
describe. A change to it changes every report in [`../golden/`](../golden/README.md), so
page, code and blessed reports go into one pull request. The pages of darwin.wickra.org are
in [wickra-darwin-site](https://github.com/wickra-lib/wickra-darwin-site).
