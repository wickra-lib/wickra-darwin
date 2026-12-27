# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.4] - 2026-12-27

Corrected documentation and refreshed dependencies; the library code is unchanged.

### Changed

- **Built on wickra-core 2.2.2.** Fifteen bounded oscillators, among them
  `Stochastic`, `WilliamsR`, `Cmo` and `Tsi`, stay inside their documented range at
  saturation; other values of these indicators move by at most a few units in the last
  place.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.3 ->
  =0.2.4 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **A release is not measured by Codecov.** A version bump changes generated
  version strings, which counted as untested lines; the tests run as before.
- **macOS is tested once, after the merge.** `ci.yml` runs a pull request on
  Linux and Windows; the push to `main` adds one macOS job that runs the same steps
  for every binding, and a release publishes only once that run is green.
- **A release no longer asks Maven Central for its own version.** The check
  whether a version is already on Maven Central read it with `mvn help:evaluate`,
  which first downloads maven-help-plugin from Central; under Central's
  throttling (429) that download failed a release's Maven job. The version is
  now read from `bindings/java/pom.xml` directly.
- **The READMEs and `docs/` say what the search does today.** The quick starts of Rust and
  C# lacked the required `mutation_rate` and `crossover_rate` and were refused, the others
  searched over a single candle, and the Go one imported a module `go get` does not
  install. The npm WebAssembly package is wasm-pack's bundler build without `init()`. The
  pages still described the four-indicator allowlist, called the hall of fame of the golden
  searches empty and gave a genome without trades a fitness of minus infinity; it is 0.
- **Dependency updates from Dependabot (#123-#126):** `@napi-rs/cli` 3.11.1 in the Node.js
  lock file, `exec-maven-plugin` 3.7.0 in the Java example, `Microsoft.NET.Test.Sdk`
  18.12.0 and thirteen GitHub Actions.

### Fixed

- **The Java and R examples counted eight generations instead of five.** They counted the
  key `generation`, which the winners in `best` have as well. They now print the hall of
  fame too, as the other languages do.

### Security

- **`Cargo.lock` takes `serde_json` 1.0.157, `serde` 1.0.230 and `pin-project-lite`
  0.2.19:** `cargo deny check` failed on the advisories of `serde_json` 1.0.154
  (RUSTSEC-2026-0649, -0650, -0659) and on the yanked `serde` 1.0.229.

## [0.2.3] - 2026-11-27

A release of the build and release pipeline; the library code is unchanged.

### Changed

- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.2 ->
  =0.2.3 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **The Maven sources jar no longer carries the native libraries.** The release
  workflow stages every platform's library into the resources before the
  deploy, and the sources jar packed them a second time. A release's size on
  Maven Central roughly halves (measured on wickra-impact 0.2.2: the sources jar
  drops from 3.6 MB to 7 KB, the jar is unchanged).
- **The GitHub Release no longer waits on Maven Central.** Central can refuse a
  release over its monthly publishing limits after every other registry has
  published it, and the release page then never appeared. It now does, and the
  jar is attested in a job of its own once Central has taken it.
- **PyPI uploads go through PyPA's publishing action** instead of
  `maturin upload`, which maturin has deprecated. maturin still builds every
  wheel; token, files and the skip of versions already on PyPI are unchanged.
- **CI retries Maven Central's throttling** (429 and 5xx, eight times with a
  back-off of up to five minutes), and the link check skips r-universe's pages,
  which answer every non-browser client with a Cloudflare challenge.
- **Draft pull requests start no CI.** Every job of the workflows that run
  on pull requests skips a draft, and marking it ready for review starts
  the full run.
- **CI caches the Maven repository with restore-keys.** setup-java's own
  cache keyed on the pom alone, so every version bump started empty and
  fetched every plugin from Maven Central again; in a release train that ran
  into Central's 429 throttling. A changed pom now restores the previous
  cache and downloads only what is new.
- **A draft pull request cannot be merged by accident.** The ci-ok gate
  now runs on a draft and fails there; skipped, it counted as passed and let
  auto-merge merge a draft the moment it was marked ready, before its CI ran.

## [0.2.2] - 2026-11-26

A maintenance release: it follows wickra-core 2.2.0, builds on Rust 1.100 and
Go 1.27, and ships the refreshed dependency tree.

### Changed

- **Built on wickra-core 2.2.0** (from 2.1.0). The lock takes the indicator
  core's release; the caret requirement already admitted it. Saturated `Rsi` and
  `StochRsi` values are now exactly 100 (and 0), and `TtmSqueeze` detrends its
  momentum per bar, as the reference does, with a warmup of `2 * period - 1`;
  anything here that runs those indicators can report different values with it.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.1 ->
  =0.2.2 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 70 crates at their
  latest releases within the declared ranges. The npm and Python dev locks are
  re-resolved the same way. The refresh itself changes no manifest.
- **Dependabot's monthly updates** (GitHub Actions, Cargo, Maven, npm, NuGet): 7
  pull requests, each checked against the versions the rest of the family holds.
- **CI and release workflow:** point osv-scanner at the Python lockfiles it was
  silently skipping; install the Node binding with npm ci now that the lock
  names every platform package; correct the action version comments Dependabot
  left behind; ignore the Python extension maturin develop builds; use
  setup-java's *-env-var inputs.

### Fixed

- **Builds on Rust 1.100.** Its `clippy::used_underscore_items` fires on the
  code `#[pymodule]` generates for an underscore-named module function. The
  function has a plain name now and `#[pyo3(name = "_...")]` keeps the extension
  module's import name unchanged.
- **The Go binding links on Windows with Go 1.27,** which rejects
  `-l:<name>.dll` in `#cgo LDFLAGS` as an invalid flag. It is `-l<name>` now;
  the MinGW linker resolves that to the same DLL.

### Security

- **rustix 1.1.6** in the lockfile, for RUSTSEC-2026-0486: xattr functions
  marked unwritten bytes as initialised when given a zero-length buffer.
- **The GHSA-6w46-j5rx-g56g entry is gone from `osv-scanner.toml`.** It
  covered the pytest 8.4.2 pin of the Python 3.9 CI row. That row runs the
  suite without pytest, so no lock carries an affected pytest any more, and
  osv-scanner reported the entry as unused.

## [0.2.1] - 2026-10-28

A maintenance release: the evolution engine and its results are unchanged.

### Changed

- **Built on wickra-core 2.1.0.** The lock takes the indicator core's minor
  release; the `2.0` requirement already admitted it. It adds `RunningDrawdown`
  and updates `MaxDrawdown` in amortised O(1) with the same values; nothing here
  computes differently.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.2.0 ->
  =0.2.1 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **uv 0.13.5** for the lockfile bootstrap in `scripts/update-lockfiles.sh`.
- **The ecosystem list quotes the backtest registry's count** (495) for the
  products that resolve indicators through it, rather than the core's 514.

### Fixed

- **`central-publishing-maven-plugin` 0.12.0** for the Java binding. Since
  early October the GitHub runners carry Maven 3.10.0, which writes
  `maven-metadata-local.xml` and `_remote.repositories` into the staging
  directory; 0.11.0 bundles them, and Central rejects the deployment with
  "Bundle has content that does NOT have a .pom file".

## [0.2.0] - 2026-10-06

A follow-up release on the wickra 2.0 family.

### Changed

- **Built on wickra 2.0 and wickra-backtest 0.2.0.** `wickra-core` moves from
  1.0 to 2.0, the formula-audit release of the indicator core; the exact pin on
  `wickra-backtest` moves from =0.1.9 to =0.2.0; every tracked lockfile
  follows. Indicators the audit corrected return the values of their published
  definitions; wickra's changelog lists them, with the warmup changes and the
  new defaults.

## [0.1.5] - 2026-09-27

A follow-up release: the evolutionary search and its bindings are unchanged. It
pins wickra-backtest 0.1.9, whose strategy-spec schema is now generated by
schemars 1.x -- the same schema, still draft 07 -- so schemars 0.8 leaves this
repository's dependency tree.

### Changed

- **Built on wickra-backtest 0.1.9.** The exact pin on `wickra-backtest` moves
  from =0.1.8 to =0.1.9, and every tracked lockfile follows. Besides the family
  crates the locks move `ref-cast` 1.0.27 (new), `ref-cast-impl` 1.0.27 (new),
  `schemars` 0.8.22 -> 1.2.2, `schemars_derive` 0.8.22 -> 1.2.2,
  `serde_derive_internals` 0.29.1 -> 0.30.0.
- **The Node binding's build-tool tree matches the family.** The packages
  `bindings/node/package-lock.json` holds only for `@napi-rs/cli` 3.10.4 are
  resolved again, so every repository in the family builds with one identical
  tree; the CLI itself, which generates the committed loader, stays.
- **The READMEs show the organization's banner as vectors,** so its text stays
  sharp at any width and zoom.

## [0.1.4] - 2026-09-23

A maintenance release: the evolutionary search and its bindings are unchanged.
It publishes the refreshed dependency tree and toolchain pins.

### Added

- **The Node binding reports which artifact it loaded.** The loader generated
  by `@napi-rs/cli` 3.10.4 exports `__napiBindingTarget` -- `'native'` for the
  native addon, otherwise the WASI flavor it resolved -- and follows a
  `NAPI_RS_NATIVE_LIBRARY_PATH` override to a WASI loader instead of
  misreporting it as native. Typed in `index.d.ts`.

### Changed

- **Built on wickra-core 1.0.6.** The lock takes the indicator core's latest
  release; the `1.0` requirement already admitted it.
- **The family pins follow the owners' releases.** `wickra-backtest` =0.1.7 ->
  =0.1.8 -- the exact pins this repository keeps on its siblings move to the
  versions those repositories release in the same train, and every tracked
  lockfile follows.
- **Third-party dependencies refreshed.** `Cargo.lock` takes 65 crates to their
  newest versions compatible with the Rust floor (the lock now resolves
  MSRV-aware, see below), run across the family in one pass so every repository
  resolves the same day's versions. The refresh itself changes no manifest.
- **The lockfile resolves for the Rust floor.** `.cargo/config.toml` sets
  `incompatible-rust-versions = "fallback"`, so `cargo update` takes the newest
  version the workspace's `rust-version` can build rather than the newest
  release -- the setting compile, copilot and shazam already carried, now
  family-wide. Without it, a routine refresh elsewhere in the family raised the
  icu crates to 2.3.0, which declares Rust 1.88, above a 1.86 floor. Re-resolved
  under it, the lock steps back to the newest versions the floor can build for
  `wasip2`, `wit-bindgen`.
- **`@napi-rs/cli` 3.10.4** for the Node binding, the family's line.
- **uv 0.12.18** for the lockfile bootstrap in `scripts/update-lockfiles.sh`,
  with all four platform checksums moved together.
- **The README's static badges are served by the organization** rather than
  hot-linked from shields.io, so they no longer break when shields is down.

### Fixed

- **The Go README names the published module.** Its badge and `go get` line
  pointed at the in-repo path `github.com/wickra-lib/wickra-darwin/bindings/go`,
  which the Go proxy never serves; they now name the mirror
  `github.com/wickra-lib/wickra-darwin-go`, as the other bindings' READMEs do.

### Tests

- **The command envelope and the config wrapper are covered from Rust.**
  `command_json` is driven through set-spec, evolve and best, rebinding and
  every malformed envelope; a config reads as JSON and as TOML and malformed
  input is refused in both; the version pair names the crate and its engine.

## [0.1.3] - 2026-09-17

### Fixed

- **The Java binding loads the library it ships.** The jar carries the native
  library under `native/<os>-<arch>/` -- the release pipeline stages every
  platform there -- but the loader only ever looked at `-Dnative.lib.dir` and
  the working directory, so a Maven Central consumer got a jar it could not
  load without pointing the JVM at a library it had to build itself. The loader
  now resolves in wickra's order: `-Dnative.lib.dir` when set, the bundled copy
  extracted to a temporary file, every `target/release` or `target/debug` up
  the tree from the working directory and the class's own location, then the
  bare name.

### Changed

- **Family pins follow the owners' releases:** wickra-backtest =0.1.6 -> =0.1.7. No code of this repository changes; the engine it links is the one those releases ship.
- **Every README follows wickra's shape.** A cross-repo scan compared the
  heading skeleton of each README against wickra's and this repository's
  differed throughout. The root README opens as wickra's does (banner, badges,
  the one-liner, the live-demo and ecosystem lines, no separate H1), the
  License section carries wickra's wording and its `### Contribution` clause,
  and the shared sections run in wickra's order. Each binding README is
  `Install`, `Quick start`, `Benchmark`, `Documentation`, `Security`,
  `Disclaimer`, `License` with the product's own surface and protocol notes
  as subsections; the registry pages that render them now say how to report a
  vulnerability and under which licence the package ships.
  `examples/README.md` lists every language the way wickra's does, with the
  commands the CI examples job runs; the per-language example READMEs,
  `fuzz/README.md` and the `## Editing the docs` section of
  `docs/README.md` exist as they do in wickra.

### Changed

- **wickra-backtest 0.1.6.** The engine pin moves from `=0.1.4` to the release
  the family is on; the lock follows. A cross-repo scan lined the 24 wickra-lib
  repositories up, and the only other thing this one spelled differently was the
  example job's `dotnet-version`, which now reads `8.0.x` like the siblings'.

### Changed

- **wickra-backtest 0.1.6.** The engine pin moves from `=0.1.4` to the release
  the family is on; the lock follows. A cross-repo scan lined the 24 wickra-lib
  repositories up, and the only other thing this one spelled differently was the
  example job's `dotnet-version`, which now reads `8.0.x` like the siblings'.

### Changed

- **uv 0.12.15 for the lockfile script.** `scripts/update-lockfiles.sh`
  bootstraps 0.12.15 (was 0.12.13); the pin and all four release
  checksums move together, taken from the release's `.sha256` files.

## [0.1.2] - 2026-09-14

### Fixed

- **The R package installs on macOS and Windows.** r-universe built the
  first release on every platform and failed on ten of thirteen: the package
  object linked the C ABI library but nothing bundled it, so macOS could not
  load `@rpath/libwickra_*.dylib`, and `Makevars.win` still expected the
  header and library through environment variables that r-universe never
  sets, so the Windows link found no symbols at all. The package is in the
  family's form now: `configure` / `configure.win` stage the library into
  `src/`, `install.libs.R` bundles it beside the package object (the DLL under
  its `_abi` name, the dylib and the `.so`), `Makevars.win` links the import
  library `configure.win` builds, a shipped `tests/smoke.R` runs inside the
  tarball, and `DESCRIPTION` states the R floor.
- **Floats re-parse to the value that was printed.** `serde_json` now runs
  with `float_roundtrip`: its default parser is fast and may land a ULP off,
  so a spec's float could come back as a neighbour and the spec hash, which
  hashes the canonical text, would differ for one logical spec. The
  `spec_parse` fuzz target asserts exactly this round-trip.

## [0.1.1] - 2026-09-14

### Fixed

- The release workflow uploads the Java jar the provenance job attests. The
  first release published every registry but ended with nothing to attest for
  Java: the Maven job never uploaded a `java-jar` artifact.
- `examples/rust` is a workspace member. It was detached with its own
  `Cargo.lock` that nothing refreshed, so scanners saw a second, older resolve
  beside the root lock.

## [0.1.0] - 2026-09-14

### Fixed

- **CI is green again.** The napi glue (`bindings/node/index.js`) was stale
  against the locked CLI, so the in-sync check failed on every Node job; it
  is regenerated. `search_space.rs` used a `match` where clippy 1.98 wants
  `?`. The Examples job ran `cargo run -p wickra-darwin-example` against a
  crate that is not a workspace member, pointed `dotnet run` at a project
  directory that does not exist, and the Node and C# examples depended on
  the npm and NuGet packages, which are not published yet: the Rust example
  runs by manifest path, the C# one is `Evolve`, and both examples now
  reference the binding in this checkout (`file:` / `ProjectReference`),
  which is also what un-breaks CodeQL's C# autobuild. osv-scanner runs with
  `--no-resolve`, since the Java example's dependency on the unpublished
  org.wickra artefact cannot be resolved from Maven Central until the
  release exists.
- **The Maven Central publish is idempotent, and waits as long as Central
  takes.** A sibling's first release deployed successfully and still went red:
  Central published after the plugin's default 30-minute wait had expired,
  and a rerun could only fail on the duplicate. The release workflow now skips
  a version already on Central, the plugin waits up to two hours
  (`waitMaxTime`), and the job has the budget for it.
- **The engine pins are exact** (`wickra-backtest = "=0.1.4"`, and the
  exchange client where it is used), as the released siblings pin them, so a
  newer patch on one side cannot leave two copies of the engine in one graph.
- zizmor's `self-repository` note is a documented policy (`.github/zizmor.yml`)
  rather than an open alert per workflow; uv 0.12.13 for the lockfile script.
- **The Python 3.9 CI row runs without pytest.** pytest 9.x requires 3.10,
  so that row could only pin 8.4.2, below the fix for GHSA-6w46-j5rx-g56g
  with no backport. The 3.9 lock carries maturin only, and the row runs the
  same test modules through `bindings/python/tests/run_without_pytest.py`
  (plain functions, plain asserts); 3.10 and up run them under pytest as
  before.
- **The R package builds for WebAssembly on r-universe.** `configure`
  refused the wasm target outright, which would have left the `wasm-release`
  job red on every build. The r-universe wasm image ships cargo and
  emscripten, so `configure` now builds the C ABI staticlib from the release
  tag's source for `wasm32-unknown-emscripten` right there and links it into
  the package object, the way the released siblings do.
- **The exported R functions are documented.** `wkdarwin_new`, `wkdarwin_command`
  and `wkdarwin_version` carried roxygen comments but no generated `man/` pages,
  which `R CMD check` reports as a WARNING on every platform.
- **The two published crates carried names the release could not upload.**
  `darwin-core` and `darwin-cli` are outside the org's crates.io token scope,
  which creates new crates under the `wickra-` prefix only; `cargo publish` on
  either name returns 403 at upload while `--dry-run` passes, and because the
  publish jobs run in parallel the release would have landed on PyPI, npm,
  NuGet, Maven Central and the Go mirror without ever reaching crates.io.
  `darwin-cli` is also taken -- crates.io folds `-` and `_`, and `darwin_cli`
  0.1.1 belongs to someone else -- and `release.yml` already published
  `-p wickra-darwin`, a package that did not exist. The core is now
  `wickra-darwin-core` and the CLI crate `wickra-darwin`, matching the binary
  it ships and the shape of every released sibling. Directories keep their
  names; only the packages and the `wickra_darwin_core` path moved. The
  same audit ran across the family (xray paid for this with its first tag).

- **`cargo-deny` was set to warn about duplicated crates, so it noted that split
  and moved on.** It is an error now. Only four duplicates exist across this
  workspace and each is a crate part-way through a major release reached through
  two ecosystems; they are skipped by name with the reason recorded, so a fifth
  still fails. Verified by putting 6.1.3 back and watching the check fail on
  `convert_case` before the compiler ever ran.

- **`actionlint` failed on five shell constructs the screener had already
  fixed.** `a && b || c` is not if-then-else -- when the publish succeeded but
  the echo failed, the fallback branch ran and reported "already published";
  `local pkg=$(basename …)` and `export PATH="$(cygpath …)"` hide the command's
  exit status behind `local`/`export`; and an asset count taken from `ls` breaks
  on a filename containing a newline. The runner-label config the linter needs
  for `windows-11-arm` was missing too.

- **The search never evaluated a single candidate.** `to_strategy_spec` wrote
  operands as `{"ref": "rsi"}` and `{"const": 50.46}`, but
  `wickra_backtest::Operand` is an untagged enum whose `Ref` variant is a bare
  string and whose `Const` variant is a bare number. Every candidate failed to
  deserialise, `evaluate` skipped it with `continue`, and a candidate that
  scores nothing becomes `NEG_INFINITY` -- which is not finite, so it is
  filtered out of both the generation statistics and the hall of fame.

- **The failure was silent, and the corpus had blessed it.** A run in which
  nothing deserialised still returns a well-formed report: `evaluated: 0`,
  `best: 0.0`, and an empty `best` list. Every binding printed `hall of fame: 0`
  without complaint, and all five golden expectations recorded that. The two
  tests that should have caught it could not: one walks `report.best` to check
  each spec parses and was iterating an empty list, the other compared a history
  of zeros against itself. Three tests now pin the property directly -- every
  generation scores its whole population, the hall of fame fills to the spec's
  `top`, and a sampled genome round-trips into `StrategySpec`.

- **The throughput table timed a search that ran no backtests.** With every
  candidate failing to parse, the loop never reached the engine, so a table
  headed "backtests per second" was measuring sampling and a failed
  deserialisation. Re-measured after the fix: **~122 K-448 K backtests/second**,
  up from the ~110 K-285 K reported before. The work count was also off by one
  generation -- the loop scores the initial population before it breeds, so the
  total is `population x (generations + 1) x symbols`.

- **Three steps of the `examples` job ran a file that is not here.** Python,
  Node.js and R each invoked `examples/<lang>/scan.*` -- the screener's file
  name, left over from the port -- so they died on a missing file before
  reaching any assertion.

- **Every language step asserted `"symbol":"BBB"`**, a line from the screener's
  scan report that no example here prints. Each step now matches a string its
  own example emits, read off the format string rather than guessed: the
  assertions were checked against a real run of each example.

- **The Rust example's lockfile pinned the pre-migration engine.** It still held
  `wickra-core` 0.9.9 and `wickra-backtest` 0.1.0 while the workspace declares
  1.0 and 0.1.4, so cargo silently repaired the lock on every build and the
  example was the one reach measured against a different engine than the rest.

- **The C++ example now goes through the C++ hull.** It called the C functions
  directly and rebuilt the two-call length protocol by hand -- the very thing
  `wickra_darwin.hpp` exists to remove -- which left the shipped C++ surface
  built by nothing. Verified by running both: the C and C++ examples print
  byte-identical output.

- **Every C++ hull used the include guard `WICKRA_SCREENER_HPP`.** The C headers
  beside them are guarded correctly; only the `.hpp` files shared one name, so
  including two of the family's headers in the same translation unit dropped the
  second silently. Proven by compiling a file that includes two of them and
  names a class from each: `'Env' is not a member of 'wickra'`. All seven now
  compile standalone and together.

- **The hull's usage example could not run.** It showed a spec shaped
  `{"universe":[...]}` and `{"cmd":"scan"}`, the screener's, which this core
  rejects twice over. It now shows this repository's own spec fields and one of
  its own commands.

- **The release notes named the wrong package.** They told a reader
  `install.packages("wickrafeaturestore")` from r-universe, where this package
  is `wickradarwin`. These notes go out with the GitHub release: a reader
  following them installs a different library.

- **The issue and pull-request templates asked for a `FeatureSpec`**, a type
  this repository does not have, so a contributor was asked to attach something
  that does not exist. `GOVERNANCE.md`, `SUPPORT.md` and `CONTRIBUTING.md`
  carried the same substitution, along with the screener's "condition schema"
  for a core that has no conditions.

- **The R `configure` scripts still defined `wkscreen_download`**, the last
  trace of the screener's prefix — the CI-visible half of which already had to
  be fixed once.

- **Six SHA-pinned actions sat on two lines across the family**, and two of the
  splits were inside this repository. `actions/setup-node` is pinned at the same
  commit everywhere, but some call sites annotated it `# v6.4.0`; GitHub's tag
  list says that commit is **v7.0.0** and v6.4.0 is a different one. Dependabot
  reads that comment to decide what to bump, so a wrong one misdirects the tool
  meant to keep the pin current. `Swatinem/rust-cache` ran at two commits at
  once, the older behind a floating `# v2`. Every pin now matches what the
  sibling repositories run, each target checked against the upstream tag list.

- **The CI Java example step compiled a file that is not there.** The `examples`
  job was ported from the screener, whose Java example is a single
  `examples/java/Scan.java` built with `javac`. This repository ships a Maven
  project instead, so the step compiled a missing file and then asserted on
  output the example never prints. It now builds the binding into the local
  repository and runs the example through `mvn exec:exec`, the way the example's
  own javadoc documents -- verified by running it.

- **The `examples` job installed a lockfile that is not here.** It names
  `.github/requirements/ci-dev-py3.txt`, and so does `scripts/update-lockfiles.sh`,
  but the directory held a single `ci-dev.txt` that nothing referenced. The split
  is not cosmetic: the Python matrix includes 3.9, and that single lock pinned
  `pytest==9.1.1` and `iniconfig==2.3.0`, both of which declare
  requires-python >= 3.10.

- **The `python` job installed unpinned.** `pip install maturin pytest` is a
  fetch of whatever the index serves that minute -- the exact thing the locked
  file exists to prevent. It now installs the hash-locked row for its
  interpreter, and the advisory the 3.9 pin sits inside is recorded with its
  reason in `osv-scanner.toml`.

- **Dependabot watched directories that do not exist**, so it reported nothing
  and the silence read as calm. `nuget` pointed at `WickraCompile.Tests`, a
  project name from another repository; `pip` did not cover
  `/.github/requirements` and `npm` did not cover `/examples/node`.

- **The workspace's own core was pinned as a range.** `wickra-darwin-core` was named
  six times as `version = "0.1"` -- a caret range -- and the root manifest
  carried no `[workspace.dependencies]` entry for it at all. A published
  `wickra-darwin` 0.1.0 would have accepted `wickra-darwin-core` 0.1.99, a crate resolving
  against a core it was never built against, in a workspace whose whole point is
  that the pieces move together. It also hid the line from `bump_version.py` and
  `check_version_sync.py`, both of which look for the exact version.

- **`release.yml` overwrote the binding READMEs before packing.** Three steps
  copied the root README over `bindings/python/README.md` (wheel and sdist) and
  `bindings/node/README.md`. They date from when the bindings had no README of
  their own; they do now, one per registry, and `check_readme_links.py` exists to
  keep their links absolute because a relative link is dead on PyPI and npm. The
  copy threw that away and shipped the root README, whose links are relative by
  design. The remaining relative links in the C, C#, Go and WASM READMEs are
  absolute now.

- **The Python wheel would have shipped without its licence texts.**
  `bindings/python/` carried neither `LICENSE-MIT` nor `LICENSE-APACHE`, so
  maturin had nothing to include, while every crate and the release archive
  carry both.

- **`SECURITY.md` named a support policy for releases that do not exist yet.**
  It promised fixes for "the latest `0.x` release line" where there is no
  released line; it now says plainly that nothing is published and names `0.1.0`
  as the first version that will be.

- **`CITATION.cff` described the wrong project.** The abstract and the keyword
  list were the feature store's, describing a feature matrix for an evolutionary
  search. `CITATION.cff` is what GitHub's citation box and Zenodo quote back at
  a reader as the project's own words, so it is the one file where a wrong
  description is the project saying it.

- **The Ecosystem section repeated two claims their own repositories had already
  corrected**: DARWIN at "millions of backtests per second" across "the
  514-indicator space", where its benchmark says hundreds of thousands over the
  registry, and GENOME as "a 514-dim live vector", where the dimension is
  whatever the spec's feature list names.

- **The search space was four indicators wide while the README claimed 514.**
  `indicator_kind` was an allowlist of `sma`, `ema`, `rsi` and `atr`, and every
  other name was rejected. It also declared each of them as taking one
  parameter, which is true of those four and false in general — `Macd` takes
  three, `BollingerBands` two — so a multi-parameter indicator was unreachable
  twice over.

- **The throughput claim contradicted this repository's own benchmark.** The
  README, the banner alt text and `ARCHITECTURE.md` all said "millions of
  backtests per second"; `BENCHMARKS.md` reports **~110 K–285 K**. The claim is
  now the measured range, and `ARCHITECTURE.md` cites the file rather than
  restating a number that can drift from it.

- **A sampler fallback substituted `Sma` for an unresolvable name.** Unreachable,
  because `validate` resolves every name first — and the worst possible answer
  if it ever were reached: searching a different indicator than the spec asked
  for, silently.

- **CONTRIBUTING.md described a repository that is not this one** — feature
  kinds, label kinds, `docs/FEATURES.md`, `docs/LABELS.md`, all of it
  wickra-feature-store's. This is what has been failing the link check on
  `main`.

- **`CMAKE_CXX_STANDARD` asked for C++14** while the C++ hull requires C++17.
  Nothing compiled it, so nothing found out.

### Added

- **Registry-resolved search space.** Any name the engine can execute can be
  searched, with the arity the registry reports, so the space DARWIN samples
  from and the space the engine can run are the same set by construction rather
  than by two lists happening to agree.

- **Batch-search tests in every binding.** Python, Node, Go, Java, C#, R, WASM
  and C each check that the same seed reproduces the same search through that
  boundary, that a three-parameter indicator is searchable at all, and that an
  unknown name is refused.

- **A golden test for the C binding**, which had none: all five committed specs,
  byte-identical, plus `golden/data.json` so any binding can load the corpus
  without a CSV parser of its own.

- The blueprint scaffold: `LICENSES/`, `docs/README.md`, the five long-form
  issue templates, the CodeQL config, the actionlint and CodSpeed workflows, the
  five check scripts, a C++ hull, licence copies in every published crate and
  npm package, and a WASM example.

- CI gains `osv`, `links`, `binding-surface`, `semver`, `fuzz-smoke`,
  `examples` and `python-wheel-container-smoke`; the release pipeline gains the
  `gate` and `guard` jobs, provenance over the nupkg, jar and C ABI archives, a
  Maven artifact on the release page, and a Go mirror that builds before it
  publishes.

### Changed

- **The family pins move to the published releases.** `wickra-backtest` comes
  from crates.io at 0.1.4 rather than a git rev, and `wickra-core` rises from
  0.9 to 1.0, so the tree carries one set of indicator types rather than two
  that share none.

### Added

- Repository scaffold: governance, supply-chain configuration (`deny.toml`,
  `lychee.toml`, `osv-scanner.toml`, `repo-metadata.toml`), the Rust workspace
  (`wickra-darwin-core`, `wickra-darwin`, `darwin-bench`) with the language-binding crates,
  and the `wickra-backtest` git dependency (the O(1) engine DARWIN evolves
  strategies against).
- `wickra-darwin-core`: the evolutionary search — `EvolveSpec`, `SearchSpace` /
  `RuleGrammar` / `IndicatorGene`, the `StrategySpec` genome with seeded
  `SplitMix64` crossover and mutation, `Fitness` (Sharpe / PnL / Calmar), and the
  `evolve` loop returning a deterministic `EvolveReport` (hall of fame + history).
- `wickra-darwin` CLI over the core (`--spec`, `--data`, `--stdin`, `--format`,
  `--seed`, `--top`).
- Ten language bindings (Rust, Python, Node.js, WASM natively; C, C++, C#, Go,
  Java, R over a C ABI hub), each forwarding `command_json` verbatim for a
  byte-identical search.
- Golden corpus (fixed-seed specs + blessed reports) and the test suite
  (conformance, golden replay, determinism equivalence, proptest invariants),
  fuzz targets and the criterion benchmark crate.
- The full CI/CD matrix (fmt, clippy, tests on 3 OS × 2 feature sets, MSRV,
  coverage, cargo-deny, the ten-language jobs, CodeQL, Scorecard, zizmor, link
  and metadata checks) plus a USER-GO-gated release pipeline.
- Documentation: `README`, per-binding READMEs, and `docs/` (architecture,
  evolution, genome, fitness, determinism, cookbook); `BENCHMARKS.md` with
  measured backtests-per-second figures.

[Unreleased]: https://github.com/wickra-lib/wickra-darwin/compare/v0.2.4...HEAD
[0.2.4]: https://github.com/wickra-lib/wickra-darwin/compare/v0.2.3...v0.2.4
[0.2.3]: https://github.com/wickra-lib/wickra-darwin/compare/v0.2.2...v0.2.3
[0.2.2]: https://github.com/wickra-lib/wickra-darwin/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/wickra-lib/wickra-darwin/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/wickra-lib/wickra-darwin/compare/v0.1.5...v0.2.0
[0.1.5]: https://github.com/wickra-lib/wickra-darwin/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/wickra-lib/wickra-darwin/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/wickra-lib/wickra-darwin/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/wickra-lib/wickra-darwin/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/wickra-lib/wickra-darwin/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/wickra-lib/wickra-darwin/releases/tag/v0.1.0
