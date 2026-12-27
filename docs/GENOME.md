# The genome

Darwin does not invent a strategy representation — it evolves the same
[`StrategySpec`](https://github.com/wickra-lib/wickra-backtest) that
`wickra-backtest` already runs. A genome **is** a `StrategySpec`; the operators
below produce valid specs by construction.

## The search space

A `SearchSpace` bounds what a genome may contain:

```jsonc
{
  "indicators": [                              // the palette the genome draws from
    { "name": "rsi", "param_ranges": [ { "min": 2, "max": 30, "step": 1 } ] },
    { "name": "sma", "param_ranges": [ { "min": 5, "max": 50, "step": 5 } ] }
  ],
  "rules": "single_threshold",                 // the RuleGrammar (see below)
  "max_conditions": 1                          // how many conditions a rule may AND
}
```

- **`IndicatorGene`** = a `name` plus one `ParamRange` per parameter. The name is one
  the registry of `wickra-backtest` knows, as written there (`Macd`) or with a small
  first letter (`macd`); it needs as many ranges as the indicator has parameters, three
  for `macd`, two for `BollingerBands`. Every `ParamRange` needs `step > 0` and
  `max >= min`.
- **`ParamRange`** = `{ min, max, step }`, with a `step` of 1 if you leave it out.
  Sampling and mutation snap parameter values to this grid, so genomes stay on a
  discrete, reproducible lattice.
- **`SearchSpace::validate`** rejects an empty indicator list, `max_conditions < 1`,
  unknown indicators, wrong arity and non-positive steps.

Two things it does not reject. A **name used twice** is one indicator in the rendered
spec, with the parameters of the later entry; for a fast and a slow `Sma` write one of
them `sma` and the other `Sma`. And an indicator that reads **something other than the
candles**, a funding rate, an order book, a second asset, is accepted although a search
has only candles to give it: it never has a value, and a rule on it never trades.

## The rule grammar

`RuleGrammar` decides how sampled indicators become entry/exit conditions:

| Grammar             | JSON tag            | Shape |
|---------------------|---------------------|-------|
| `SingleThreshold`   | `single_threshold`  | one indicator compared to a constant (`rsi < 30`). |
| `CrossoverPair`     | `crossover_pair`    | one indicator crossing another (`sma` crosses above `ema`); with a single indicator in the space, a threshold. |
| `ConjunctionAll`    | `conjunction_all`   | up to `max_conditions` conditions ANDed together. |

## Operators

All operators draw from the run's single `SplitMix64` PRNG, so a fixed seed fixes
every choice.

- **`sample_spec`** — draw a fresh genome: parameters for every indicator of the
  space from their `ParamRange` grids, then an entry and an exit rule per the grammar.
  Which indicators the rules read is drawn too. The `sizing` is always a fixed
  fraction of 10%.
- **`crossover(a, b)`** — combine two parent genomes gene-by-gene into a child.
- **`mutate(genome)`** — with probability `mutation_rate` each, draw a parameter anew
  from its whole grid, and in a rule the indicator it reads, the comparison and the
  constant.

## Identity and canonicalisation

- **`to_strategy_spec(genome, symbol, timeframe)`** renders the genome as the
  `StrategySpec` JSON the engine runs — entry/exit conditions built from
  `ref`/`const` operands and comparison tags (`gt`, `lt`, …), crosses as
  `{ tag: [ref, ref] }`.
- **`spec_hash`** hashes the genome from a **canonical** serialisation
  (`canonicalize` + `round8` on floats), so two genomes that differ only by
  float noise or key order hash equal. The hash is the ranking tie-break and the
  golden identity — see [DETERMINISM.md](DETERMINISM.md).

## See also

- [EVOLUTION.md](EVOLUTION.md) — where the operators are called.
- [FITNESS.md](FITNESS.md) — how a genome is scored.
