# dagux

Use dagux when you want bom detect on XML documents to fail loudly in CI instead of quietly in production.

Bom detect checks for XML documents (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about bom detect
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/dagux/releases) and [wiki](https://github.com/tahuq/dagux/wiki)

## Quick start

```sh
npx dagux sample.xml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--json", "sample.xml"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

An XML declaration's encoding must match the actual bytes. That alone justifies a check. Add the fact that attribute order is not significant, so canonical form needs sorting.

## Setup

```sh
npm install github:tahuq/dagux
```

Zero dependencies; requires Node 20 or newer.

## Checks

- CDATA sections and escaped text are equivalent after parsing.
- Whitespace between elements may or may not be significant.
- Namespace prefixes are arbitrary; only the URI identifies the namespace.
- External entities can read local files if the parser resolves them (XXE).

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

No automatic repair of broken elements; they are listed instead.

## Common questions

**Does it touch the original XML documents?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

An XML declaration's encoding must match the actual bytes. Attribute order is not significant, so canonical form needs sorting. CDATA sections and escaped text are equivalent after parsing. Whitespace between elements may or may not be significant. Namespace prefixes are arbitrary; only the URI identifies the namespace. External entities can read local files if the parser resolves them (XXE).

## Example run

```
[OK] dagux element=1 an XML declaration's encoding must match the actual bytes
[FIXABLE] dagux element=2 attribute order is not significant, so canonical form needs 
[WARN] dagux element=3 CDATA sections and escaped text are equivalent after parsing
[FIXABLE] dagux element=4 whitespace between elements may or may not be significant
[WARN] dagux element=5 namespace prefixes are arbitrary; only the URI identifies th
[FIXABLE] dagux element=6 external entities can read local files if the parser resolve
[WARN] dagux element=7 an XML declaration's encoding must match the actual bytes
[OK] dagux element=8 attribute order is not significant, so canonical form needs 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
