# Wickra Darwin examples — C#

`Evolve/Program.cs` writes sixteen bars into a `StringBuilder`, lets the
[C# binding](../../bindings/csharp) search over them and counts what is in the report. It
runs on the engine of this checkout, so that one is built first:

```bash
cargo build -p wickra-darwin-c --release
```

## Run

```bash
dotnet run --project examples/csharp/Evolve
```

## The examples

| Example | What it does |
|---------|--------------|
| `Evolve/Program.cs` | Top-level statements, `using var darwin`, and `GetArrayLength()` on `history` and `best`. |
