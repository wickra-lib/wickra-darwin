# Wickra Darwin WASM examples

`evolve.html` runs a search when you press the button and shows how the best fitness grows
from one generation to the next. Press it again: the seed is the same, so is the table.

## Build

```bash
wasm-pack build bindings/wasm --target web     # writes the pkg/ the page imports
```

## Serve

```bash
python -m http.server 8000     # in the repository root
```

The page is then at <http://localhost:8000/examples/wasm/evolve.html>. It has to come from
a server, because a browser does not import modules into a page opened from disk.

## Demos

| Demo | What it shows |
|------|---------------|
| `evolve.html` | Ten candidates over four generations on two symbols; below the table the whole report as JSON. Change `seed` in the script for another search. |

## See also

- [`bindings/wasm/README.md`](../../bindings/wasm/README.md) — the npm package, and a search
  in a worker.
- [`docs/EVOLUTION.md`](../../docs/EVOLUTION.md) — why the table has a row more than the
  spec has generations.
