# lobux

lobux exists because plural rules on locale identifiers kept going wrong in our scripts.

Plural rules checks for locale identifiers (python, single file, no dependencies)

## Documentation

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Setup

```sh
pip install git+https://github.com/tahuq/lobux
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m lobux sample.locale
```

From code:

```python
from main import run

code = run(["--stop", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N locales |
| `--no-output` | only the exit status matters |
| `--json` | emit a JSON array of findings |

## The problem

What goes wrong in practice: script subtags like zh-Hant matter more than region for Chinese; and separately, plural rules vary: some languages have six plural forms.

## Checks

- BCP 47 tags use hyphens while POSIX locales use underscores.
- Sorting order depends on locale, not on code point order.
- Fallback chains decide what a user sees when a translation is missing.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.

**Large inputs?**
It reads locales incrementally, so memory use stays low.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.


## Reporting issues

Open an issue with the smallest locale that shows the problem.

## Reference

Script subtags like zh-Hant matter more than region for Chinese. Plural rules vary: some languages have six plural forms. BCP 47 tags use hyphens while POSIX locales use underscores. Sorting order depends on locale, not on code point order. Fallback chains decide what a user sees when a translation is missing. Number formatting swaps comma and period between locales.

## Example run

```
[FIXABLE] lobux locale=1 script subtags like zh-Hant matter more than region for Chin
[WARN] lobux locale=2 plural rules vary: some languages have six plural forms
[OK] lobux locale=3 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] lobux locale=4 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Everything is a command-line option. Results on stdout, errors on stderr.

## Releases

- No release yet.
