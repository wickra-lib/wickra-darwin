<p align="center">
  <a href="https://wickra.org"><img src="https://raw.githubusercontent.com/wickra-lib/.github/main/profile/wickra-banner.svg?v=515-8" alt="Wickra Darwin — evolutionary strategy search at hundreds of thousands of backtests per second" width="100%"></a>
</p>

[![CI](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/ci.svg)](https://github.com/wickra-lib/wickra-darwin/actions/workflows/ci.yml)
[![codecov](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/codecov.svg)](https://codecov.io/gh/wickra-lib/wickra-darwin)
[![Maven Central](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/maven.svg)](https://central.sonatype.com/artifact/org.wickra/wickra-darwin)
[![License: MIT OR Apache-2.0](https://raw.githubusercontent.com/wickra-lib/.github/main/profile/badges/wickra-darwin/license.svg)](https://github.com/wickra-lib/wickra-darwin#license)

# Wickra Darwin — Java

---

**Evolutionary search for trading rules — for Java. `org.wickra:wickra-darwin` — prebuilt native library inside the jar, no JNI, no system dependencies.**

For a strategy that has to survive its worst month: search for the best Calmar ratio,
return over the deepest drawdown, and get rules your backtester can load, not a black box.

## Requirements

**JDK 22 or later**, because the engine is called through the Foreign Function & Memory
API. Start the JVM with `--enable-native-access=ALL-UNNAMED`.

## Install

Maven:

```xml
<dependency>
  <groupId>org.wickra</groupId>
  <artifactId>wickra-darwin</artifactId>
  <version>0.2.3</version>
</dependency>
```

Gradle:

```kotlin
implementation("org.wickra:wickra-darwin:0.2.3")
```

The engine travels in the jar and is unpacked when `Darwin` is first used; with
`-Dnative.lib.dir=<dir>` the JVM takes the one in that folder instead. In a checkout
`cargo build -p wickra-darwin-c` puts it into `target/debug`, where `mvn test` looks.

## Quick start

```java
import java.util.Locale;
import java.util.StringJoiner;
import org.wickra.darwin.Darwin;

public class Search {
    static double price(int i) {
        return 100 + 10 * Math.sin(i / 7.0);
    }

    public static void main(String[] args) {
        String spec = """
            {"seed":1,"population":40,"generations":10,"elitism":1,"top":3,
             "mutation_rate":0.2,"crossover_rate":0.6,"fitness":"calmar",
             "search_space":{
               "indicators":[{"name":"rsi","param_ranges":[{"min":2,"max":30}]}],
               "rules":"single_threshold"}}""";

        StringJoiner bars = new StringJoiner(",", "[", "]");
        for (int i = 0; i < 200; i++) {
            double a = price(i), b = price(i + 1);
            bars.add(String.format(Locale.ROOT,
                "{\"time\":%d,\"open\":%.2f,\"high\":%.2f,\"low\":%.2f,\"close\":%.2f,\"volume\":10}",
                1700000000L + i * 3600L, a, Math.max(a, b) + 1, Math.min(a, b) - 1, b));
        }

        try (Darwin darwin = new Darwin(spec)) {
            darwin.command("{\"cmd\":\"evolve\",\"data\":{\"BTCUSDT\":" + bars + "}}");
            System.out.println(darwin.command("{\"cmd\":\"best\",\"n\":1}"));   // "fitness":720.35496242
        }
    }
}
```

`evolve` returns the whole report, `best` a part of it without searching again. A spec it
cannot use is an `IllegalArgumentException`, a command it cannot answer is JSON with
`"ok":false`; the commands are explained in
[ARCHITECTURE.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/ARCHITECTURE.md#the-command_json-seam).
`close()` frees the native memory, hence the `try`.

## Benchmark

About 188 000 backtests a second for 64 genomes on three symbols, and 191 000 when they
breed for twenty generations instead of five. A longer search therefore costs what its
generations cost, no more
([BENCHMARKS.md](https://github.com/wickra-lib/wickra-darwin/blob/main/BENCHMARKS.md)).

## Documentation

- **Java API page:** <https://darwin.wickra.org/api/java>
- **Example:** [`Evolve.java`](https://github.com/wickra-lib/wickra-darwin/blob/main/examples/java/src/main/java/org/wickra/darwin/examples/Evolve.java)
- **From the first population to the hall of fame:** [EVOLUTION.md](https://github.com/wickra-lib/wickra-darwin/blob/main/docs/EVOLUTION.md)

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
