<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Darwin — evolutionary strategy search at hundreds of thousands of backtests per second" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/ci.svg)](https://github.com/wickra-lib/wickra-darwin/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-darwin)
[![NuGet](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/nuget.svg)](https://www.nuget.org/packages/Wickra.Darwin)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/license.svg)](https://github.com/wickra-lib/wickra-darwin#license)

# Wickra Darwin — C#

---

**Evolutionary search for trading rules — for C#. `dotnet add package Wickra.Darwin` — prebuilt native library, no system dependencies.**

Which RSI period, which threshold, and is a MACD the better exit? Write the ranges down
and let 64 candidates compete for twenty rounds, instead of nesting one `for` loop per
parameter.

## Install

```bash
dotnet add package Wickra.Darwin     # .NET 8 or later
```

The search engine is native code and comes with the package, one build per platform. For
a checkout build it with `cargo build -p wickra-darwin-c --release`.

## Quick start

```csharp
using System.Text.Json;
using Wickra.Darwin;

const string spec = """
{"seed":7,"population":64,"generations":20,"fitness":"sharpe",
 "mutation_rate":0.2,"crossover_rate":0.6,"elitism":1,
 "search_space":{
   "indicators":[
     {"name":"rsi",  "param_ranges":[{"min":5,"max":30,"step":1}]},
     {"name":"macd", "param_ranges":[{"min":8,"max":16,"step":2},
                                     {"min":20,"max":30,"step":2},
                                     {"min":5,"max":12,"step":1}]}],
   "rules":"single_threshold"}}
""";

static double Price(int i) => 100 + 10 * Math.Sin(i / 7.0);

var candles = Enumerable.Range(0, 200).Select(i => new
{
    time = 1700000000 + i * 3600,
    open = Math.Round(Price(i), 2),
    high = Math.Round(Math.Max(Price(i), Price(i + 1)) + 1, 2),
    low = Math.Round(Math.Min(Price(i), Price(i + 1)) - 1, 2),
    close = Math.Round(Price(i + 1), 2),
    volume = 10,
});

using var darwin = new Darwin(spec);
string report = darwin.Command(JsonSerializer.Serialize(
    new { cmd = "evolve", data = new { BTCUSDT = candles } }));

using var parsed = JsonDocument.Parse(report);
JsonElement winner = parsed.RootElement.GetProperty("best")[0];
Console.WriteLine(winner.GetProperty("fitness"));     // 0.67904327
Console.WriteLine(winner.GetProperty("spec"));        // a StrategySpec, ready to run
```

The spec is checked in the constructor, down to the number of ranges an indicator needs,
three for `macd`; what does not fit is an `ArgumentException`. What `Command` takes is in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/ARCHITECTURE.md#the-command_json-seam).

## Benchmark

64 genomes over ten symbols are scored at about 394 000 backtests a second, so twenty
generations of them, 13 440 backtests, are a matter of some 35 ms
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-darwin/blob/main/BENCHMARKS.md)).

## Documentation

- **C# API page:** <https://darwin.wickra.org/api/csharp>
- **Example:** [`Program.cs`](https://github.com/wickra-lib/wickra-darwin/blob/main/examples/csharp/Evolve/Program.cs)
- **Sharpe, PnL or Calmar:** [FITNESS.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/FITNESS.md)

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
