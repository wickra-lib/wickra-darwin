<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Darwin — evolutionary strategy search at hundreds of thousands of backtests per second" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/ci.svg)](https://github.com/wickra-lib/wickra-darwin/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-darwin)
[![GitHub release](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/release.svg)](https://github.com/wickra-lib/wickra-darwin/releases/latest)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/license.svg)](https://github.com/wickra-lib/wickra-darwin#license)

# Wickra Darwin — C / C++

---

**Evolutionary search for trading rules — for C / C++. `cargo build -p wickra-darwin-c --release` — a prebuilt shared/static library plus a generated `wickra_darwin.h`, no system dependencies.**

A strategy search as a library call: candles and the ranges to search go in as one string,
the best rules come back as another. In between the library keeps every core busy, and
your program needs no thread of its own.

## Install

```bash
# wickra-darwin-c-<target>.tar.gz with header, shared and static library:
#   https://github.com/wickra-lib/wickra-darwin/releases
```

C++ has a header more in the repository,
[`wickra_darwin.hpp`](https://github.com/wickra-lib/wickra-darwin/blob/main/bindings/c/include/wickra_darwin.hpp):
`wickra::Darwin` frees its handle itself and throws `wickra::DarwinError`.

### Building from this repository (contributors)

```bash
cargo build -p wickra-darwin-c --release      # into target/release/
# after a change to the ABI; CI compares the header with the committed one
cbindgen --config cbindgen.toml --crate wickra-darwin-c --output include/wickra_darwin.h
```

## Quick start

[`examples/c/evolve.c`](https://github.com/wickra-lib/wickra-darwin/blob/main/examples/c/evolve.c) is the runnable example the CI smoke job executes; in full:

```c
/* A runnable C example: evolve strategy specs over a small deterministic
 * universe through the wickra-darwin C ABI and print the search summary. Every
 * language example builds the same universe and prints the same summary. */
#include <math.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#include "wickra_darwin.h"

static const char *SPEC =
    "{\"seed\":7,\"population\":10,\"generations\":4,"
    "\"mutation_rate\":0.2,\"crossover_rate\":0.6,\"fitness\":\"sharpe\","
    "\"search_space\":{\"indicators\":[{\"name\":\"rsi\",\"param_ranges\":[{\"min\":2,\"max\":30}]}],"
    "\"rules\":\"single_threshold\",\"max_conditions\":1},\"elitism\":1,\"top\":3}";

/* Build the shared 16-bar universe as an evolve command JSON. */
static void build_command(char *out, size_t cap) {
    size_t n = 0;
    n += (size_t)snprintf(out + n, cap - n, "{\"cmd\":\"evolve\",\"data\":{\"SYM\":[");
    for (int i = 0; i < 16; i++) {
        double close = 100.0 + 8.0 * sin(i / 4.0) + 0.1 * i;
        double open = 100.0 + 8.0 * sin((i - 1) / 4.0) + 0.1 * (i - 1);
        double high = (close > open ? close : open) + 1.0;
        double low = (close < open ? close : open) - 1.0;
        n += (size_t)snprintf(out + n, cap - n, "%s{\"time\":%ld,\"open\":%.3f,\"high\":%.3f,\"low\":%.3f,\"close\":%.3f,\"volume\":1000}",
                              i > 0 ? "," : "", 1700000000L + (long)i * 3600, open, high, low, close);
    }
    snprintf(out + n, cap - n, "]}}");
}

int main(void) {
    WickraDarwin *darwin = wickra_darwin_new(SPEC);
    if (!darwin) {
        fprintf(stderr, "failed to build darwin\n");
        return 1;
    }
    char cmd[2048];
    build_command(cmd, sizeof(cmd));

    int len = wickra_darwin_command(darwin, cmd, NULL, 0);
    if (len < 0) {
        fprintf(stderr, "command failed: code %d\n", len);
        wickra_darwin_free(darwin);
        return 1;
    }
    char *buf = (char *)malloc((size_t)len + 1);
    if (!buf) {
        wickra_darwin_free(darwin);
        return 1;
    }
    wickra_darwin_command(darwin, cmd, buf, (size_t)len + 1);

    printf("wickra-darwin %s\n", wickra_darwin_version());
    printf("report bytes: %d\n", len);

    free(buf);
    wickra_darwin_free(darwin);
    return 0;
}
```

### Surface

```c
typedef struct WickraDarwin WickraDarwin;

WickraDarwin *wickra_darwin_new(const char *spec_json);   /* NULL on an invalid spec */
void          wickra_darwin_free(WickraDarwin *handle);   /* NULL-safe */
int32_t       wickra_darwin_command(WickraDarwin *handle, const char *cmd_json,
                                    char *out, uintptr_t cap);
const char   *wickra_darwin_version(void);                /* static NUL string */
```

A search costs time, so the program above asks twice and searches once: the first call runs
`evolve` and returns the length of the report, the second one, with the same command, only
copies it. Change a single byte of the command in between and it is a new search. A length
below zero is `-1` for a null pointer, `-2` for a command that is not UTF-8 and `-3` for a
panic that was caught.

`{"cmd":"best","n":1}` afterwards returns the winner alone, from memory. A command that
fails is answered with `{"ok":false,"error":...}`; all four commands are in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/ARCHITECTURE.md#the-command_json-seam).

## Benchmark

About 122 000 backtests a second for 16 genomes on three symbols, 448 000 for 256 genomes
on ten, with every core at work:
[BENCHMARKS.md](https://github.com/wickra-lib/wickra-darwin/blob/main/BENCHMARKS.md).

## Documentation

- **C and C++ API page:** <https://darwin.wickra.org/api/c>
- **Examples:** [`evolve.c` and `evolve.cpp`](https://github.com/wickra-lib/wickra-darwin/tree/main/examples/c)
- **What a search space may hold:** [GENOME.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/GENOME.md)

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
