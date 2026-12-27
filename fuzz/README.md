# Fuzzing Wickra Darwin

A search space comes from the user: ranges that end before they start, a step of zero, an
indicator without parameters. What passes the validation must be safe to sample, to cross
and to run. These [cargo-fuzz](https://rust-fuzz.github.io/book/cargo-fuzz.html) targets
look for a space that is not.

## Setup

```bash
cargo install cargo-fuzz
rustup toolchain install nightly-2026-07-01     # the date ci.yml pins
```

## Targets

| Target | What it exercises |
| --- | --- |
| `spec_parse` | Arbitrary bytes as an `EvolveSpec`. |
| `sample_spec` | The first eight bytes are the seed, the rest is a `SearchSpace` to draw a genome from. |
| `crossover_mutate` | Two genomes out of such a space, crossed and mutated. |
| `evolve_run` | A whole search over three bars, with at most 16 candidates and four generations. |

## Run

```bash
# From the repository root:
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu spec_parse
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu sample_spec
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu crossover_mutate
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu evolve_run
```

They run until something breaks. CI gives each of them half a minute:

```bash
cargo +nightly-2026-07-01 fuzz run --target x86_64-unknown-linux-gnu evolve_run -- -max_total_time=30
```
