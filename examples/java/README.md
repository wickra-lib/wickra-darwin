# Wickra Darwin examples — Java

`Evolve.java` holds spec, candles and search in one class and depends on the
[Java binding](../../bindings/java) alone. Before the first run the engine is built and the
binding installed into your local Maven repository:

```bash
cargo build -p wickra-darwin-c --release
mvn -f bindings/java/pom.xml -q install -DskipTests
```

## Run

```bash
mvn -f examples/java/pom.xml -q compile exec:exec -Dnative.lib.dir="$PWD/target/release"
```

The pom hands `--enable-native-access` and the folder of the engine to the JVM it starts,
which `exec:java` could not do.

## The examples

| Example | What it does |
|---------|--------------|
| `src/main/java/org/wickra/darwin/examples/Evolve.java` | Counts the generations by their `evaluated` and the winners by their `spec_hash`. |
