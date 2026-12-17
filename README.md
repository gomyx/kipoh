# kipoh

I wrote kipoh after the third time spf scan in email addresses and headers broke a release; it is one Python file.

kipoh - spf scan for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/kipoh/releases) and [wiki](https://github.com/gomyx/kipoh/wiki)

## Motivation

Background. Display names with commas must be quoted. On top of that, header lines must be folded under 998 characters.

## Getting it

```sh
pip install git+https://github.com/gomyx/kipoh
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kipoh sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- Internationalized addresses need SMTPUTF8 support end to end.
- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

Display names with commas must be quoted. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists.

## Sample output

```
kipoh [pass] address #1: display names with commas must be quoted
kipoh [note] address #2: header lines must be folded under 998 characters
kipoh [note] address #3: the local part is case-sensitive by spec but almost never in
kipoh [note] address #4: internationalized addresses need SMTPUTF8 support end to end
kipoh [repair] address #5: plus addressing (user+tag) is supported by many providers bu
kipoh [pass] address #6: a valid syntax says nothing about whether the mailbox exists
kipoh [note] address #7: display names with commas must be quoted
kipoh [note] address #8: header lines must be folded under 998 characters
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
