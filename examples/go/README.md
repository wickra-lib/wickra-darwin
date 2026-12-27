# Wickra Darwin examples — Go

`evolve.go` lets the [Go binding](../../bindings/go) breed four generations of RSI rules.
Its `go.mod` replaces the module by the one in this repository, which looks for the
library here:

```bash
cargo build -p wickra-darwin-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_darwin.so bindings/go/lib/linux_amd64/
```

## Run

```bash
cd examples/go && go run .
```

## The examples

| Example | What it does |
|---------|--------------|
| `evolve.go` | Writes the candles with a `strings.Builder` and reads back how many generations and winners there are. |
