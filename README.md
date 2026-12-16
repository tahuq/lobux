# lobux

Lint-style accept sort checks for media types, implemented in TypeScript with zero dependencies.

Accept sort checks for media types (typescript, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about accept sort
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/lobux/releases) and [wiki](https://github.com/tahuq/lobux/wiki)

## The problem

Edge cases drive this project. Example one: multipart boundaries must not appear inside any part body. Example two: parameters like charset are part of the media type and change its meaning.

## Setup

```sh
npm install github:tahuq/lobux
```

Zero dependencies; requires Node 20 or newer.

## Quick start

```sh
npx lobux sample.mime
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--stop", "sample.mime"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--first N` | check only the first N types |
| `--json` | emit a JSON array of findings |
| `--from-stdin` | take input on standard input |

## Checks

- Type and subtype are case-insensitive, parameter values may not be.
- Application/octet-stream is the safe default for unknown binary data.
- Browsers sniff content and may ignore a declared type unless nosniff is set.
- File extensions map to types differently across operating systems.

## Common questions

**Does it touch the original media types?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Multipart boundaries must not appear inside any part body. Parameters like charset are part of the media type and change its meaning. Type and subtype are case-insensitive, parameter values may not be. Application/octet-stream is the safe default for unknown binary data. Browsers sniff content and may ignore a declared type unless nosniff is set. File extensions map to types differently across operating systems.

## Example run

```
[OK] lobux type=1 multipart boundaries must not appear inside any part body
[WARN] lobux type=2 parameters like charset are part of the media type and chang
[OK] lobux type=3 type and subtype are case-insensitive, parameter values may 
[FIXABLE] lobux type=4 application/octet-stream is the safe default for unknown bin
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Unclear input is flagged rather than interpreted. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
