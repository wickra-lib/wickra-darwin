<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Darwin — evolutionary strategy search at hundreds of thousands of backtests per second" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/ci.svg)](https://github.com/wickra-lib/wickra-darwin/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-darwin)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/npm.svg)](https://www.npmjs.com/package/wickra-darwin)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/license.svg)](https://github.com/wickra-lib/wickra-darwin#license)

# Wickra Darwin — Node.js

---

**Evolutionary search for trading rules — for Node.js. `npm install wickra-darwin` — prebuilt native binary, no system dependencies.**

*Find me a crossover that worked on this chart.* A visitor picks the coin, your server
picks the ranges, and the answer is a strategy in JSON that the page can show, store and
backtest again.

## Install

```bash
npm install wickra-darwin     # Node.js 22 or newer; x64 and arm64 on Linux, macOS and Windows
```

## Quick start

```js
const { Darwin } = require("wickra-darwin");

const spec = {
  seed: 1, population: 40, generations: 10,
  mutation_rate: 0.2, crossover_rate: 0.6, elitism: 2, top: 3,
  fitness: "pnl",
  search_space: {
    indicators: [
      { name: "ema", param_ranges: [{ min: 3, max: 15 }] },
      { name: "sma", param_ranges: [{ min: 20, max: 60, step: 5 }] },
    ],
    rules: "crossover_pair",
  },
};

const price = (i) => 100 + 10 * Math.sin(i / 20);
const candles = Array.from({ length: 400 }, (_, i) => ({
  time: 1700000000 + i * 3600,
  open: price(i), close: price(i + 1),
  high: Math.max(price(i), price(i + 1)) + 1,
  low: Math.min(price(i), price(i + 1)) - 1,
  volume: 10,
}));

const darwin = new Darwin(JSON.stringify(spec));
const report = JSON.parse(darwin.command(JSON.stringify({ cmd: "evolve", data: { BTCUSDT: candles } })));
const { fitness, spec: winner } = report.best[0];
console.log(fitness, winner.entry, winner.indicators);
// 637.48543007 { cross_above: [ 'ema', 'sma' ] } with an ema of 14 and an sma of 20
```

`report.history` has the best, mean and worst fitness of each generation, ready for a
chart. A bad spec and a bad command both throw, with the reason as the message; the
commands are in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/ARCHITECTURE.md#the-command_json-seam).

## Benchmark

`command` returns when the search is over, and the event loop waits for it: about 0.12
seconds for 256 genomes, twenty generations and ten symbols, at 448 000 backtests a
second. Put anything larger into a worker thread
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-darwin/blob/main/BENCHMARKS.md)).

## Documentation

- **Node.js API page:** <https://darwin.wickra.org/api/node>
- **Example:** [`examples/node/evolve.js`](https://github.com/wickra-lib/wickra-darwin/blob/main/examples/node/evolve.js)
- **Thresholds, crossovers, conjunctions:** [GENOME.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/GENOME.md#the-rule-grammar)

## Security

Found a security issue? **Please don't open a public issue.** Report it privately
via the repository's *Security* tab (*"Report a vulnerability"*) or email
**support@wickra.org** with a subject line starting `[wickra security]`. Full
policy: <https://github.com/wickra-lib/wickra-darwin/blob/main/SECURITY.md>.

## Disclaimer

Wickra Darwin is a research tool, provided "as is" without warranty of any kind.
Evolutionary search optimises a fitness objective over historical data — a strong
in-sample fitness is not evidence of out-of-sample performance, and overfitting is
the default outcome, not the exception. Nothing here is financial advice; any
strategy you deploy is your responsibility, and trading carries risk of loss.

## License

Licensed under either of [Apache-2.0](https://github.com/wickra-lib/wickra-darwin/blob/main/LICENSE-APACHE)
or [MIT](https://github.com/wickra-lib/wickra-darwin/blob/main/LICENSE-MIT) at your option.
