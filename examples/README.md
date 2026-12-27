# Wickra Darwin examples

A search small enough to follow: sixteen hourly bars of a wave, ten candidates per
generation, an RSI of 2 to 30 and one threshold each for entry and exit. The seed is 7.

## What every example prints

```
wickra-darwin 0.2.4
generations: 5
hall of fame: 3
```

Five, because the four generations of the spec come after the first population. The three
in the hall of fame score 0: on so few bars none of the rules it tried earned
anything. For a search with a result take the one under
[Example datasets](#example-datasets). C and C++ print the length of the report instead of
the last two lines. All commands start in the repository root.

## Rust — `examples/rust/`

```bash
cargo run -q --manifest-path examples/rust/Cargo.toml
```

| Example | What it does |
| --- | --- |
| `src/main.rs` | Goes through `command_json`, like the other languages; `evolve(&data, &spec)` is the shorter way in Rust. |

## C / C++ — `examples/c/`

```bash
cargo build -p wickra-darwin-c --release
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

| Example | What it does |
| --- | --- |
| `evolve.c` | Writes the bars into a fixed buffer with `snprintf`, asks for the length, then for the report. |
| `evolve.cpp` | Has a `std::string` for each of the two. |

## C# — `examples/csharp/`

```bash
cargo build -p wickra-darwin-c --release
dotnet run --project examples/csharp/Evolve
```

| Example | What it does |
| --- | --- |
| `Evolve/Program.cs` | Formats the prices with the invariant culture; a decimal comma would break the JSON. |

## Go — `examples/go/`

```bash
cargo build -p wickra-darwin-c --release      # then stage it, see examples/go/README.md
cd examples/go && go run .
```

| Example | What it does |
| --- | --- |
| `evolve.go` | Counts the entries of the report as `json.RawMessage`, without decoding them. |

## R — `examples/r/`

```bash
R CMD INSTALL bindings/r
Rscript examples/r/evolve.R
```

| Example | What it does |
| --- | --- |
| `evolve.R` | Builds the bars with `vapply` and counts keys in the answer, so it needs no JSON package. |

## Java — `examples/java/`

```bash
cargo build -p wickra-darwin-c --release
mvn -f bindings/java/pom.xml -q install -DskipTests
mvn -f examples/java/pom.xml -q compile exec:exec -Dnative.lib.dir="$PWD/target/release"
```

| Example | What it does |
| --- | --- |
| `src/main/java/org/wickra/darwin/examples/Evolve.java` | One class, one search, no JSON library. |

## Python — `examples/python/`

```bash
pip install wickra-darwin
python examples/python/evolve.py
```

| Example | What it does |
| --- | --- |
| `evolve.py` | The bars are a list of dicts, the report is another one. |

## Node.js — `examples/node/`

The example's `package.json` points at `../../bindings/node`, which has to be built once:

```bash
( cd bindings/node && npm install --no-audit --no-fund && npx napi build --platform --release )
( cd examples/node && npm install --no-audit --no-fund )
node examples/node/evolve.js
```

| Example | What it does |
| --- | --- |
| `evolve.js` | Reads `report.history.length` and `report.best.length`. |

## WASM — `examples/wasm/`

```bash
wasm-pack build bindings/wasm --target web
python -m http.server 8000     # then open http://localhost:8000/examples/wasm/evolve.html
```

| Example | What it does |
| --- | --- |
| `evolve.html` | A longer search than the others: two symbols of 250 bars, RSI and MACD, the best fitness of each generation in a table. |

## Example datasets

[`data/`](data/) has what the command line tool needs for the same spec on forty bars,
enough for rules that trade:

| File | What it is |
|------|------------|
| [`data/candles/sine.csv`](data/candles/sine.csv) | one symbol, a sine wave, with a header line; the file name is the symbol |
| [`data/specs/evolve.json`](data/specs/evolve.json) | the `EvolveSpec` of the programs above |

```bash
cargo run -p wickra-darwin -- --spec examples/data/specs/evolve.json --data examples/data/candles
# the winner, found in generation 1, has a Sharpe of 0.4957 a bar
```
