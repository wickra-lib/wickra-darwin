# Wickra Darwin examples — R

`evolve.R` is base R and the [R package](../../bindings/r). To run it on the engine of
this checkout, install the package against it:

```bash
cargo build -p wickra-darwin-c --release
export WKDARWIN_INC="$PWD/bindings/c/include" WKDARWIN_LIB="$PWD/target/release"
export LD_LIBRARY_PATH="$WKDARWIN_LIB:$LD_LIBRARY_PATH"     # on Windows: PATH
R CMD INSTALL bindings/r
```

## Run

```bash
Rscript examples/r/evolve.R
```

## The examples

| Example | What it does |
|---------|--------------|
| `evolve.R` | Searches with seed 7; run it twice and compare, `set.seed()` changes nothing. |
