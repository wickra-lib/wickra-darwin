# Threat Model

## Assets

Wickra Darwin holds no secrets, keys or funds. It reads strategy specs and candle
data and emits search results. The asset is availability: an untrusted spec must
not exhaust host resources.

## Actors

- **Operator** — runs a search on trusted or semi-trusted specs.
- **Spec author** — supplies the `StrategySpec` genome and search configuration,
  which may be untrusted.

## Trust boundary

Outside input enters the core in one place, the JSON handed to `command_json`: the
`EvolveSpec` with its search space, and the candles. Both are untrusted until they
are parsed and validated. Trusted are the process that calls the library and the
`wickra-backtest` engine it is linked with.

## Threats & mitigations

- **Resource exhaustion via search size.** Population × generations bounds the total
  work. Both are explicit in the spec and must be at least 1; there is no upper
  limit, so a service that takes specs from outside has to set its own.
- **Malformed spec JSON.** Specs round-trip through `wickra_backtest::StrategySpec`
  and are rejected on parse/validation failure; errors are reported in-band over
  the binding boundary, never as a panic.
- **Supply chain.** Dependencies are pinned; `cargo-deny`, OSV and Scorecard run
  in CI. The engine, `wickra-backtest`, comes from crates.io at an exact version.

## Out of scope

Network access, credential handling and order execution — Darwin performs none of
these.
