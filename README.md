# zekix-scale-trace

Small TypeScript command for scale trace across measured quantities, written so the output can be committed and diffed.

zekix-scale-trace - scale trace for measured quantities, in TypeScript


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about scale trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/gomyx/zekix-scale-trace/releases) and [wiki](https://github.com/gomyx/zekix-scale-trace/wiki)

## Motivation

It is easy to assume this is solved. It is not: the abbreviation m can mean metre or minute depending on context, while US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/zekix-scale-trace
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx zekix-scale-trace sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.
- Floating-point rounding makes repeated unit conversion drift.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare.

## Sample output

```
zekix-scale-trace [repair] quantity #1: the abbreviation m can mean metre or minute depending on con
zekix-scale-trace [repair] quantity #2: US customary and imperial gallons differ by about 20 percent
zekix-scale-trace [repair] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
zekix-scale-trace [repair] quantity #4: kB means 1000 bytes and KiB means 1024, and tools mix them f
zekix-scale-trace [note] quantity #5: floating-point rounding makes repeated unit conversion drift
zekix-scale-trace [note] quantity #6: dimensionless ratios still need a stated base to compare
zekix-scale-trace [note] quantity #7: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
