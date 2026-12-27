<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Darwin — evolutionary strategy search at hundreds of thousands of backtests per second" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/ci.svg)](https://github.com/wickra-lib/wickra-darwin/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-darwin)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/pypi.svg)](https://pypi.org/project/wickra-darwin/)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/license.svg)](https://github.com/wickra-lib/wickra-darwin#license)

# Wickra Darwin — Python

---

**Evolutionary search for trading rules — for Python. `pip install wickra-darwin` — prebuilt wheels for Linux, macOS and Windows, nothing to compile.**

A parameter sweep in a notebook visits every point of a grid, good region or not. Darwin
spends its backtests where the last generation did well, and it also looks for the rule
itself, not only for its numbers.

## Install

```bash
pip install wickra-darwin     # CPython 3.9 or newer, no dependencies
```

## Quick start

```python
import json, math
from wickra_darwin import Darwin

spec = {
    "seed": 1, "population": 40, "generations": 10,
    "mutation_rate": 0.2, "crossover_rate": 0.6, "elitism": 2, "top": 3,
    "fitness": "sharpe",
    "search_space": {
        "indicators": [{"name": "rsi", "param_ranges": [{"min": 2, "max": 30}]}],
        "rules": "single_threshold",
    },
}

path = [100 + 10 * math.sin(i / 9) for i in range(301)]
bars = [
    {"time": 1700000000 + i * 3600, "open": a, "high": max(a, b) + 1,
     "low": min(a, b) - 1, "close": b, "volume": 10}
    for i, (a, b) in enumerate(zip(path, path[1:]))
]

darwin = Darwin(json.dumps(spec))
report = json.loads(darwin.command(json.dumps({"cmd": "evolve", "data": {"BTCUSDT": bars}})))
for winner in report["best"]:
    print(winner["fitness"], winner["spec"]["entry"], winner["spec"]["exit"])
# 0.80316397 {'ge': ['rsi', 17.76651612]} {'lt': ['rsi', 53.66951612]}
# and two more
```

`winner["spec"]` goes into `wickra-backtest` unchanged; give it candles the search has not
seen. A spec that is wrong raises `ValueError`, a command that is wrong `RuntimeError`.
`Darwin.version()` needs no object, and the commands are listed in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/ARCHITECTURE.md#the-command_json-seam).

## Benchmark

The example is a search of 440 backtests. A real one, 64 genomes on ten symbols, gets
through about 393 000 in a second; the candidates are spread over all cores by the engine,
so `multiprocessing` has nothing to add
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-darwin/blob/main/BENCHMARKS.md)).

## Documentation

- **Python API page:** <https://darwin.wickra.org/api/python>
- **Example:** [`examples/python/evolve.py`](https://github.com/wickra-lib/wickra-darwin/blob/main/examples/python/evolve.py)
- **Why a good fitness is not yet a good strategy:** [FITNESS.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/FITNESS.md#a-caveat-that-is-not-a-bug)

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
