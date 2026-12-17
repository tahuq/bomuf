# bomuf

A tiny Python checker: flash report for image metadata, readable in one sitting.

Flash report checks for image metadata (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about flash report
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/bomuf/releases) and [wiki](https://github.com/tahuq/bomuf/wiki)

## The problem

What goes wrong in practice: metadata can leak location and device details when images are shared; and separately, resizing tools often drop metadata silently.

## Setup

```sh
pip install git+https://github.com/tahuq/bomuf
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

```sh
python -m bomuf sample.exif
```

From code:

```python
from main import run

code = run(["--stop", "sample.exif"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--apply` | write fixes to a new file |
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |

## Checks

- GPS coordinates in EXIF are rationals in degrees, minutes and seconds.
- EXIF orientation means stored pixels may be rotated relative to display.
- EXIF date-times have no time zone unless the offset tags are present.
- XMP and IPTC can hold conflicting values for the same field.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads tags incrementally, so memory use stays low.

**Does it touch the original image metadata?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Pathological inputs may be slow; correctness wins.

## Reporting issues

Open an issue with the smallest tag that shows the problem.

## Reference

Metadata can leak location and device details when images are shared. Resizing tools often drop metadata silently. GPS coordinates in EXIF are rationals in degrees, minutes and seconds. EXIF orientation means stored pixels may be rotated relative to display. EXIF date-times have no time zone unless the offset tags are present. XMP and IPTC can hold conflicting values for the same field.

## Example run

```
[OK] bomuf tag=1 metadata can leak location and device details when images ar
[WARN] bomuf tag=2 resizing tools often drop metadata silently
[FIXABLE] bomuf tag=3 GPS coordinates in EXIF are rationals in degrees, minutes an
[OK] bomuf tag=4 EXIF orientation means stored pixels may be rotated relative
[WARN] bomuf tag=5 EXIF date-times have no time zone unless the offset tags are
[OK] bomuf tag=6 XMP and IPTC can hold conflicting values for the same field
[OK] bomuf tag=7 metadata can leak location and device details when images ar
[OK] bomuf tag=8 resizing tools often drop metadata silently
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
