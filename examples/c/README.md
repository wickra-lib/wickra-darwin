# Wickra Darwin — C / C++ examples

`evolve.c` is a whole program around one search: a spec, sixteen bars, a report. It uses
nothing but [`wickra_darwin.h`](../../bindings/c/include/wickra_darwin.h) and the C
library. `evolve.cpp` does it with
[`wickra_darwin.hpp`](../../bindings/c/include/wickra_darwin.hpp), and the buffer, the
second call and the clean-up are gone from the code.

## Build the library

From the workspace root:

```sh
cargo build -p wickra-darwin-c --release
```

## Build and run the examples

### With CMake (portable, used by CI)

```sh
cmake -S examples/c -B examples/c/build
cmake --build examples/c/build --config Release
ctest --test-dir examples/c/build -C Release --output-on-failure
```

### Directly with a compiler

```sh
# Linux / macOS
cc examples/c/evolve.c -I bindings/c/include -L target/release -lwickra_darwin -lm -o evolve
LD_LIBRARY_PATH=target/release ./evolve        # macOS: DYLD_LIBRARY_PATH

# Windows (MinGW gcc, linking the DLL directly)
gcc examples/c/evolve.c -I bindings/c/include target/release/wickra_darwin.dll -lm -o evolve.exe
```

## The examples

| Example | What it does |
|---------|--------------|
| `evolve.c` | Prints the version and how many bytes the report has. |
| `evolve.cpp` | Prints the same; whatever goes wrong ends up in one `catch`. |
| `batch_search_test.c` | A test: the same seed twice gives the same report, and `Macd` can be searched with its three parameters. |
| `golden_test.c` | A test: the five reports of [`golden/`](../../golden), byte for byte. |

## Usage shape

To search again on new candles keep the handle and send another `evolve`; the spec stays.
For another spec send `set_spec` first. Both are in
[`docs/ARCHITECTURE.md`](../../docs/ARCHITECTURE.md#the-command_json-seam).
