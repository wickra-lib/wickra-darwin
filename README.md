<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Darwin — evolutionary strategy search at hundreds of thousands of backtests per second" width="100%"></a>
</p>

[![Built on Wickra](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/built-on.svg)](https://github.com/wickra-lib/wickra)
[![Status](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/status.svg)](https://github.com/wickra-lib/wickra-darwin)
[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/ci.svg)](https://github.com/wickra-lib/wickra-darwin/actions/workflows/ci.yml)
[![CodeQL](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/codeql.svg)](https://github.com/wickra-lib/wickra-darwin/actions/workflows/codeql.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-darwin)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/release.svg)](https://github.com/wickra-lib/wickra-darwin/releases/latest)
[![crates.io](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/crates.svg)](https://crates.io/crates/wickra-darwin)
[![PyPI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/pypi.svg)](https://pypi.org/project/wickra-darwin/)
[![npm](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/npm.svg)](https://www.npmjs.com/package/wickra-darwin)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/nuget.svg)](https://www.nuget.org/packages/Wickra.Darwin)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-darwin)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-darwin-go)
[![R-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/license.svg)](#license)
[![OpenSSF Scorecard](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/scorecard.svg)](https://scorecard.dev/viewer/?uri=github.com/wickra-lib/wickra-darwin)
[![OpenSSF Best Practices](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/best-practices.svg)](https://www.bestpractices.dev/projects/18840)
[![Build provenance](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/provenance.svg)](https://github.com/wickra-lib/wickra-darwin/attestations)
[![Docs](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/docs.svg)](https://darwin.wickra.org)
[![Verified across 10 languages](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/verified.svg)](golden/)

---

**Evolutionary strategy search at hundreds of thousands of backtests per second
— mutates and crosses JSON strategy specs to brute-force alpha across the whole
indicator registry.**

You name the indicators, the range of each parameter and a goal; Darwin breeds trading
rules from them, generation after generation. What it breeds is the
[`StrategySpec`](https://github.com/wickra-lib/wickra-backtest) JSON that
`wickra-backtest` runs, so a winner is a strategy you can run, read and edit, not a set of
weights.

Your language and its first search: **[darwin.wickra.org](https://darwin.wickra.org)**. The
indicators a rule may use have a page each in the
[catalogue](https://docs.wickra.org/Indicators-Overview).

Wickra Darwin is one data-driven core, `wickra-darwin-core`: a population of
`StrategySpec` genomes is evolved with genetic operators (mutation + crossover
across the indicator search space) and each candidate is scored by
`wickra-backtest`. Because the engine is O(1) per tick, the loop sustains
~122 K-448 K backtests per second (see [BENCHMARKS.md](BENCHMARKS.md)) —
"AlphaZero for trading strategies." The core is
exposed as a **JSON-over-C-ABI data API** (`command_json`) in **Rust, Python,
Node.js, WASM, C, C++, C#, Go, Java and R**, plus a reference CLI.

```rust
use wickra_darwin_core::{evolve, EvolveSpec};

// A bounded search: three indicator genes over the registry, scored by Sharpe.
let spec: EvolveSpec = serde_json::from_str(r#"{
    "search_space": {
        "indicators": [
            {"name": "rsi",  "param_ranges": [{"min": 5, "max": 30, "step": 1}]},
            {"name": "sma",  "param_ranges": [{"min": 5, "max": 50, "step": 5}]},
            {"name": "macd", "param_ranges": [{"min": 8,  "max": 16, "step": 2},
                                              {"min": 20, "max": 30, "step": 2},
                                              {"min": 5,  "max": 12, "step": 1}]}
        ],
        "rules": "single_threshold"
    },
    "population": 64, "generations": 20, "fitness": "sharpe", "seed": 42,
    "mutation_rate": 0.2, "crossover_rate": 0.6
}"#)?;

// data: BTreeMap<String, Vec<wickra_backtest::Candle>>, one series per symbol
let report = evolve(&data, &spec)?;   // same seed, same winner, every time
```

## Status

**0.2.4 — the current release.** A rule may use every indicator that is computed from
candles, with all of its parameters, from any of the ten languages. The command line tool alone comes
with `cargo install wickra-darwin`; [ROADMAP.md](ROADMAP.md) has what is done and what is
open.

## Documentation

- [ARCHITECTURE.md](docs/ARCHITECTURE.md) — the crates and the evolution pipeline.
- [EVOLUTION.md](docs/EVOLUTION.md) — the loop: sampling, selection, elitism.
- [GENOME.md](docs/GENOME.md) — the `StrategySpec` genome, mutation and crossover.
- [FITNESS.md](docs/FITNESS.md) — the Sharpe / PnL / Calmar objectives.
- [DETERMINISM.md](docs/DETERMINISM.md) — why the report is reproducible everywhere.
- [Cookbook.md](docs/Cookbook.md) — practical recipes.

## How it works

An `EvolveSpec` names a `seed`, a `population` and a `generations` count,
mutation and crossover rates, a `fitness` objective (`sharpe` / `pnl` /
`calmar`) and a `SearchSpace` — the indicators the genome may draw on and the
`RuleGrammar` that wires them into entry/exit conditions. The core:

1. seeds a `SplitMix64` PRNG from `seed` and samples an initial population of
   `StrategySpec` genomes from the search space;
2. scores every genome by running it through the `wickra-backtest` engine and
   reducing the equity curve to the chosen fitness value;
3. ranks the population, carries the best `elitism` genomes over (none unless you
   ask), and breeds the rest of the next generation with crossover and mutation
   drawn from the same PRNG;
4. repeats for `generations` rounds and returns an `EvolveReport` — the hall of
   fame (best genomes, ranked by fitness then `spec_hash`) plus per-generation
   statistics.

A genome is scored on every symbol you hand over, and its fitness is the mean. A
rule that never trades scores 0.

## Determinism

The search is the golden moat: the `SplitMix64` PRNG lives in the Rust core, the
population is held in ordered collections, genomes are hashed from a canonical
serialisation, and NaN/inf fitness collapses to `NEG_INFINITY` before ranking.
The same `EvolveSpec` + candle data yields a **byte-identical `EvolveReport`** on
every run, and — because each binding forwards the command string verbatim — in
every language. The single-threaded and the `rayon`-parallel fitness paths are
byte-identical by construction (each genome is scored independently).

## Quickstart

```bash
# Evolve over a folder of candle CSVs and print the ranked hall of fame.
wickra-darwin --spec golden/specs/evolve_small.json --data golden/data
# rank | fitness  | gen | spec_hash        | spec
#    1 |   0.4071 |   4 | 5ab9c5855a8148bf | {"entry":{"gt":["rsi",9.2186275]},"exit":{"lt":[

# Emit the full EvolveReport as JSON (hall of fame + per-generation history).
wickra-darwin --spec golden/specs/evolve_small.json --data golden/data --format json

# Override the seed without editing the spec — a different search, same machinery.
wickra-darwin --spec golden/specs/evolve_small.json --data golden/data --seed 42
```

## Use in any language

The search of the quick start, from Python. It finds the same winner, because the random
numbers are drawn in the core and not in Python:

```python
import csv, json
from pathlib import Path
from wickra_darwin import Darwin

def bars(path):
    with open(path, newline="") as f:
        return [{k: json.loads(v) for k, v in row.items()} for row in csv.DictReader(f)]

data = {p.stem: bars(p) for p in Path("golden/data").glob("*.csv")}
darwin = Darwin(Path("golden/specs/evolve_small.json").read_text())
report = json.loads(darwin.command(json.dumps({"cmd": "evolve", "data": data})))
print(report["best"][0]["spec_hash"])    # 5ab9c5855a8148bf
```

How to install it and what comes next: [Python](bindings/python/README.md),
[Node.js](bindings/node/README.md), [WebAssembly](bindings/wasm/README.md),
[C and C++](bindings/c/README.md), [C#](bindings/csharp/README.md),
[Go](bindings/go/README.md), [Java](bindings/java/README.md), [R](bindings/r/README.md);
the crate is `wickra-darwin-core`. The programs in [`examples/`](examples/) search five
generations over sixteen bars.

## Project layout

```
crates/darwin-core    the library: spec, search space, genome, evolve loop, fitness
crates/darwin-cli     the wickra-darwin CLI
crates/darwin-bench   criterion micro-benchmarks (backtests/second)
bindings/*            ten language surfaces (c, python, node, wasm, csharp, go, java, r)
golden/               specs + blessed reports (the cross-language corpus)
examples/             one runnable example per language
docs/                 architecture, evolution, genome, fitness, determinism, cookbook
```

## Building everything from source

```bash
cargo build --workspace --all-features                 # Rust core + CLI + C ABI
(cd bindings/python && maturin develop --release)      # Python
(cd bindings/node   && npm ci && npm run build)        # Node
(cd bindings/wasm   && wasm-pack build --target web)   # WASM
(cd bindings/csharp && dotnet build)                   # C#
(cd bindings/go     && go build ./...)                 # Go
(cd bindings/java   && mvn -q package)                 # Java
R CMD INSTALL bindings/r                               # R
```

C#, Go, Java and R reach the search through the C library: build that one first
(`cargo build --release -p wickra-darwin-c`) and let the loader find it.

## Testing

```bash
cargo test --workspace --all-features
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo fmt --all --check
```

Five searches in [`golden/`](golden/), which between them use every rule grammar and every
objective, are run again by each binding over six symbols, and the report has to match the
stored one to the byte. `python scripts/check_binding_surface.py` asserts the ten surfaces stayed in step.

## Requirements

The workspace builds with Rust 1.86, its Node.js binding with 1.88. To use a published
package you need Python 3.9, Node.js 22, Go 1.23, Java 22, .NET 8 or R 4.1, or anything
newer. The C and C++ examples want CMake and a C11 / C++17 compiler.

Darwin depends on `wickra-backtest` for the engine it scores candidates with and
for the name -> indicator registry the search space is drawn from, and on
`wickra-core` for the indicator types. Both come from crates.io.

## Benchmarks

One backtest is one genome over one symbol. Sixteen genomes on three symbols run at about
122 000 a second, 256 genomes on ten symbols at about 448 000: the larger the search, the
less the breeding between the generations weighs. All twelve sizes are in
[BENCHMARKS.md](BENCHMARKS.md); reproduce them with `cargo bench -p darwin-bench`.

## Ecosystem

Every candidate is run by [**wickra-backtest**](https://github.com/wickra-lib/wickra-backtest)
on the indicators of [**wickra**](https://github.com/wickra-lib/wickra). A winner is a
spec these two take as it is:

- [**wickra-strategy-ci**](https://github.com/wickra-lib/wickra-strategy-ci) — pins its
  report, so that a later change to the spec or the engine shows in CI.
- [**wickra-compile**](https://github.com/wickra-lib/wickra-compile) — builds it into a
  Rust project of its own, native or for WebAssembly.

What else there is: [github.com/wickra-lib](https://github.com/wickra-lib).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Security

See [SECURITY.md](SECURITY.md) and [THREAT_MODEL.md](THREAT_MODEL.md). Search
runs on untrusted spec JSON — resource limits (population × generations) bound
the work.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or
  <http://www.apache.org/licenses/LICENSE-2.0>)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option. Use it, fork it, modify it, redistribute it — commercially or
not — file issues, send pull requests; all welcome.

### Contribution

Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall be
dual licensed as above, without any additional terms or conditions.

## Disclaimer

Wickra Darwin is a research tool, provided "as is" without warranty of any kind.
Evolutionary search optimises a fitness objective over historical data — a strong
in-sample fitness is not evidence of out-of-sample performance, and overfitting is
the default outcome, not the exception. Nothing here is financial advice; any
strategy you deploy is your responsibility, and trading carries risk of loss.
