<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Darwin — evolutionary strategy search at hundreds of thousands of backtests per second" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/ci.svg)](https://github.com/wickra-lib/wickra-darwin/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-darwin)
[![Go module](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/go.svg)](https://pkg.go.dev/github.com/wickra-lib/wickra-darwin-go)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/license.svg)](https://github.com/wickra-lib/wickra-darwin#license)

# Wickra Darwin — Go

---

**Evolutionary search for trading rules — for Go. `go get github.com/wickra-lib/wickra-darwin-go` — over the C ABI via cgo, prebuilt library bundled in the module.**

Search again every night on the newest candles, in the service that already collects
them, and log the seed with the winner. With the two and the candles anyone can repeat the
night's search and get the same report.

## Install

```bash
go get github.com/wickra-lib/wickra-darwin-go
```

It needs cgo, so a C compiler has to be there; the engine itself is in the module. Windows
looks for `wickra_darwin.dll` (`lib/windows_amd64` in the module) next to your program or
on `PATH`.

### Building from this repository (contributors)

```bash
cargo build -p wickra-darwin-c --release
mkdir -p bindings/go/lib/linux_amd64      # the directory of your GOOS_GOARCH
cp target/release/libwickra_darwin.so bindings/go/lib/linux_amd64/
cd bindings/go && go test ./...           # with the library on the loader path
```

## Quick start

```go
package main

import (
	"encoding/json"
	"fmt"
	"math"
	"strings"

	wickra "github.com/wickra-lib/wickra-darwin-go"
)

const spec = `{"seed":1,"population":40,"generations":10,"elitism":1,"top":3,
	"mutation_rate":0.2,"crossover_rate":0.6,"fitness":"sharpe",
	"search_space":{"indicators":[{"name":"rsi","param_ranges":[{"min":2,"max":30}]}],
	"rules":"single_threshold"}}`

func price(i int) float64 { return 100 + 10*math.Sin(float64(i)/7) }

func main() {
	bars := make([]string, 200)
	for i := range bars {
		a, b := price(i), price(i+1)
		bars[i] = fmt.Sprintf(`{"time":%d,"open":%.2f,"high":%.2f,"low":%.2f,"close":%.2f,"volume":10}`,
			1700000000+i*3600, a, math.Max(a, b)+1, math.Min(a, b)-1, b)
	}

	darwin, err := wickra.New(spec)
	if err != nil {
		panic(err)
	}
	defer darwin.Close()

	answer, err := darwin.Command(`{"cmd":"evolve","data":{"BTCUSDT":[` + strings.Join(bars, ",") + `]}}`)
	if err != nil {
		panic(err)
	}
	var report struct {
		Best []struct {
			Fitness float64
			Spec    json.RawMessage
		}
	}
	if err := json.Unmarshal([]byte(answer), &report); err != nil {
		panic(err)
	}
	fmt.Println(report.Best[0].Fitness, string(report.Best[0].Spec)) // 0.75713442 {"entry":...
}
```

An `error` from `Command` means the library could not take the call. A command it could not
answer, one with a spec it refuses for instance, comes back without an `error`, as
`{"ok":false,"error":...}`. The commands:
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/ARCHITECTURE.md#the-command_json-seam).

## Benchmark

16 genomes on ten symbols: about 261 000 backtests a second. 256 of them: about 435 000,
because sampling and breeding are shared by more
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-darwin/blob/main/BENCHMARKS.md)).

## Documentation

- **Go API page:** <https://darwin.wickra.org/api/go>
- **Example:** [`examples/go/evolve.go`](https://github.com/wickra-lib/wickra-darwin/blob/main/examples/go/evolve.go)
- **What makes a search repeatable:** [DETERMINISM.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/DETERMINISM.md)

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
