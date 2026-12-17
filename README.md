# tuquw

tuquw exists because include map on INI and config files kept going wrong in our scripts.

Include map checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about include map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/tuquw/releases) and [wiki](https://github.com/tahuq/tuquw/wiki)

## Setup

```sh
pip install git+https://github.com/tahuq/tuquw
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m tuquw sample.ini
```

From code:

```python
from main import run

code = run(["--json", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--first N` | check only the first N settings |
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |

## The problem

Inline comments after a value are part of the value for some parsers. That alone justifies a check. Add the fact that line continuation with leading whitespace is a Python configparser feature.

## Checks

- There is no INI standard; every parser picks its own comment and escape rules.
- Keys outside any section are accepted by some parsers and rejected by others.
- Repeated keys either override, append or raise, depending on the library.

## Common questions

**Large inputs?**
It reads settings incrementally, so memory use stays low.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Inline comments after a value are part of the value for some parsers. Line continuation with leading whitespace is a Python configparser feature. There is no INI standard; every parser picks its own comment and escape rules. Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library. Section names may or may not be case-sensitive.

## Example run

```
[OK] tuquw setting=1 inline comments after a value are part of the value for some
[FIXABLE] tuquw setting=2 line continuation with leading whitespace is a Python config
[FIXABLE] tuquw setting=3 there is no INI standard; every parser picks its own comment
[WARN] tuquw setting=4 keys outside any section are accepted by some parsers and re
[OK] tuquw setting=5 repeated keys either override, append or raise, depending on
[OK] tuquw setting=6 section names may or may not be case-sensitive
[OK] tuquw setting=7 inline comments after a value are part of the value for some
[WARN] tuquw setting=8 line continuation with leading whitespace is a Python config
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
