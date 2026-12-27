# Security policy

## Supported versions

Security fixes are applied to the latest released version, `0.2.4`, only; please
upgrade to the newest release before reporting an issue.

| Version | Supported |
|---------|-----------|
| 0.2.4 (latest) | ✅ |

## Reporting a vulnerability

Please report suspected vulnerabilities privately via
[GitHub Security Advisories](https://github.com/wickra-lib/wickra-darwin/security/advisories/new),
not in public issues. We acknowledge a report within 5 working days and coordinate a
fix and disclosure timeline with you.

## What a search does with your input

An `EvolveSpec` and the strategies it breeds are JSON. The pinned
`wickra-backtest` engine interprets them; nothing is compiled, no process is
started and no connection is opened. What a spec from a stranger can do is ask for
a lot of work: `population` and `generations` have a lower bound of 1 and no upper
one, so set your own before you run it. See [THREAT_MODEL.md](THREAT_MODEL.md).

## Verifying a release

The crates, the Python wheels and sdist, the NuGet package, the jar and the C ABI
archives carry build provenance:

```bash
gh attestation verify <file> --repo wickra-lib/wickra-darwin
```

How to read the answer, and how the npm packages, the signed tag and the
dependencies are checked, is on
[Releases and supply chain](https://docs.wickra.org/Releases-and-Supply-Chain).
