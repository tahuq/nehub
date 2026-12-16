# nehub

Use nehub when you want xml diff on XML documents to fail loudly in CI instead of quietly in production.

Xml diff checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about xml diff
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/nehub/releases) and [wiki](https://github.com/tahuq/nehub/wiki)

## The problem

An XML declaration's encoding must match the actual bytes. That alone justifies a check. Add the fact that external entities can read local files if the parser resolves them (XXE).

## Quick start

```sh
npx nehub sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- Whitespace between elements may or may not be significant.
- Attribute order is not significant, so canonical form needs sorting.
- CDATA sections and escaped text are equivalent after parsing.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Setup

```sh
npm install github:tahuq/nehub
```

Zero dependencies; requires Node 20 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

An XML declaration's encoding must match the actual bytes. External entities can read local files if the parser resolves them (XXE). Whitespace between elements may or may not be significant. Attribute order is not significant, so canonical form needs sorting. CDATA sections and escaped text are equivalent after parsing. Namespace prefixes are arbitrary; only the URI identifies the namespace.

## Example run

```
[WARN] nehub element=1 an XML declaration's encoding must match the actual bytes
[FIXABLE] nehub element=2 external entities can read local files if the parser resolve
[WARN] nehub element=3 whitespace between elements may or may not be significant
[OK] nehub element=4 attribute order is not significant, so canonical form needs 
[OK] nehub element=5 CDATA sections and escaped text are equivalent after parsing
[WARN] nehub element=6 namespace prefixes are arbitrary; only the URI identifies th
[WARN] nehub element=7 an XML declaration's encoding must match the actual bytes
[OK] nehub element=8 external entities can read local files if the parser resolve
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Results on stdout, errors on stderr. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
