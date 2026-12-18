# zovog

zovog: point it at your URLs, get a list of encode trace findings, nothing more.

zovog - encode trace for URLs, in Python


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about encode trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/zovog/releases) and [wiki](https://github.com/gomyx/zovog/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/zovog
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zovog sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. Internationalized domain names are compared in punycode form. On top of that, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## What it catches

- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Query parameter order is not significant to most servers but breaks naive caching.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
zovog [pass] URL #1: internationalized domain names are compared in punycode form
zovog [repair] URL #2: percent-encoding is case-insensitive in hex digits but many 
zovog [repair] URL #3: the WHATWG URL standard and RFC 3986 parse some inputs diffe
zovog [note] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
zovog [repair] URL #5: query parameter order is not significant to most servers but
zovog [note] URL #6: default ports (80, 443) are usually dropped in canonical for
zovog [repair] URL #7: internationalized domain names are compared in punycode form
zovog [pass] URL #8: percent-encoding is case-insensitive in hex digits but many 
zovog [pass] URL #9: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
