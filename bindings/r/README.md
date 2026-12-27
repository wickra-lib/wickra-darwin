<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Darwin — evolutionary strategy search at hundreds of thousands of backtests per second" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/ci.svg)](https://github.com/wickra-lib/wickra-darwin/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-darwin)
[![r-universe](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/r-universe.svg)](https://wickra-lib.r-universe.dev)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/license.svg)](https://github.com/wickra-lib/wickra-darwin#license)

# Wickra Darwin — R

---

**Evolutionary search for trading rules — for R. `install.packages("wickradarwin", repos = "https://wickra-lib.r-universe.dev")` — over the C ABI via `.Call`, prebuilt library fetched on install.**

Trading rules have no gradient for `optim()` to follow: a threshold is crossed or it is
not. A genetic search needs none, and this one runs its backtests in compiled code.

## Install

```r
install.packages("wickradarwin", repos = "https://wickra-lib.r-universe.dev")
```

You need R 4.1 or later with a C compiler, Rtools on Windows. The installation fetches the
search engine of the same version from GitHub.

### Building from this repository (contributors)

Name your own build of the engine, and it is taken instead:

```bash
cargo build -p wickra-darwin-c --release
export WKDARWIN_INC="$PWD/bindings/c/include" WKDARWIN_LIB="$PWD/target/release"
R CMD INSTALL bindings/r
Rscript bindings/r/tests/run_tests.R     # target/release on LD_LIBRARY_PATH, DYLD_LIBRARY_PATH or PATH
```

## Quick start

```r
library(wickradarwin)

spec <- '{"seed":1,"population":40,"generations":10,"elitism":1,"top":3,
  "mutation_rate":0.2,"crossover_rate":0.6,"fitness":"pnl",
  "search_space":{"indicators":[{"name":"rsi","param_ranges":[{"min":2,"max":30}]}],
  "rules":"single_threshold"}}'

price <- 100 + 10 * sin(0:200 / 7)
open <- head(price, -1)
close <- tail(price, -1)
bars <- sprintf('{"time":%d,"open":%.2f,"high":%.2f,"low":%.2f,"close":%.2f,"volume":10}',
  1700000000L + 0:199 * 3600L, open, pmax(open, close) + 1, pmin(open, close) - 1, close)

darwin <- wkdarwin_new(spec)
invisible(wkdarwin_command(darwin, paste0(
  '{"cmd":"evolve","data":{"BTCUSDT":[', paste(bars, collapse = ","), "]}}")))
cat(wkdarwin_command(darwin, '{"cmd":"best","n":1}'), "\n")    # "fitness":921.35118565
```

`set.seed()` has no say in this; the `seed` of the spec has, so the report is the same in
every session. A spec that cannot be used stops with an error, a command that cannot be
answered returns `"ok":false` and the script goes on. What else there is to ask:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/ARCHITECTURE.md#the-command_json-seam).

## Benchmark

On three symbols the engine scores between about 122 000 candidates a second, 16 at a
time, and 221 000, 256 at a time
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-darwin/blob/main/BENCHMARKS.md)).

## Documentation

- **R API page:** <https://darwin.wickra.org/api/r>
- **Example:** [`examples/r/evolve.R`](https://github.com/wickra-lib/wickra-darwin/blob/main/examples/r/evolve.R)
- **Searches to start from:** [Cookbook.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/Cookbook.md)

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
