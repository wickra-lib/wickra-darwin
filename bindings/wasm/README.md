<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Darwin — evolutionary strategy search at hundreds of thousands of backtests per second" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/ci.svg)](https://github.com/wickra-lib/wickra-darwin/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-darwin)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/npm.svg)](https://www.npmjs.com/package/wickra-darwin-wasm)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/license.svg)](https://github.com/wickra-lib/wickra-darwin#license)

# Wickra Darwin — WASM

---

**Evolutionary search for trading rules — for WASM. `npm install wickra-darwin-wasm` — pure WebAssembly, runs anywhere a modern JS engine does.**

Let visitors breed a strategy on their own machine: the chart is loaded, a slider sets the
population, and no server has to pay for the backtests.

## Install

```bash
npm install wickra-darwin-wasm     # wasm-pack's bundler build, for Vite or webpack
```

### Building from this repository (contributors)

```bash
wasm-pack build --target web      # a page without a bundler; it awaits init() first
```

## Quick start

In a worker, because a search keeps its thread busy to the end:

```js
// search.worker.js
import { Darwin } from "wickra-darwin-wasm";

const spec = {
  seed: 1, population: 40, generations: 10, elitism: 1, top: 3,
  mutation_rate: 0.2, crossover_rate: 0.6, fitness: "sharpe",
  search_space: {
    indicators: [{ name: "rsi", param_ranges: [{ min: 2, max: 30 }] }],
    rules: "single_threshold",
  },
};

onmessage = ({ data: candles }) => {     // [{ time, open, high, low, close, volume }, ...]
  const darwin = new Darwin(JSON.stringify(spec));
  const report = JSON.parse(darwin.command(JSON.stringify({ cmd: "evolve", data: { CHART: candles } })));
  darwin.free();
  postMessage(report.best);              // fitness and StrategySpec of the three best
};
```

Another `seed` is another search, the same `seed` the same one again, here and on a server.
The constructor and `command` throw an `Error` that says what was wrong. The commands:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/ARCHITECTURE.md#the-command_json-seam).

## Benchmark

The native engine gets its 122 000 to 448 000 backtests a second from all cores. In the
browser it has one thread, and nobody has measured it there; begin with a small population
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-darwin/blob/main/BENCHMARKS.md)).

## Documentation

- **WebAssembly API page:** <https://darwin.wickra.org/api/wasm>
- **A page that shows the fitness of each generation:** [`examples/wasm/evolve.html`](https://github.com/wickra-lib/wickra-darwin/blob/main/examples/wasm/evolve.html)
- **One thread or many, the same report:** [DETERMINISM.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/DETERMINISM.md#parallel--sequential)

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
