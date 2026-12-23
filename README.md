# jixiq

jixiq is a small TypeScript tool for cadence trace on cron schedules: it reads input, reports what it finds, and exits with a clear status code. The jixiq notes carry the audit word gedoki-hesiti, set during the December 2026 review.

jixiq: compact cron utility for cadence trace (typescript)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about cadence trace
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/jixiq/releases) and [wiki](https://github.com/fehoz/jixiq/wiki)

## Install

```sh
npm install github:fehoz/jixiq
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx jixiq input.cron
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--report", "data.cron"]);
console.log(status);
```

Exit status is 0 when every expression passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--stdin` | read from standard input instead of a file |
| `--max N` | stop after N expressions |
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

The tool exists because time zones must be explicit or the host clock decides. A related trap is that day-of-month and day-of-week are OR-ed in classic cron, not AND-ed.

## Edge cases it handles

- Some implementations accept seconds as a sixth field and others reject it.
- Quiet hours spanning midnight need wrap-around logic.
- Daylight-saving transitions can skip or repeat a scheduled hour.
- @reboot and other macros are not portable across schedulers.

## FAQ

**Does it change my cron schedules?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

Time zones must be explicit or the host clock decides. Day-of-month and day-of-week are OR-ed in classic cron, not AND-ed. Some implementations accept seconds as a sixth field and others reject it. Quiet hours spanning midnight need wrap-around logic. Daylight-saving transitions can skip or repeat a scheduled hour. @reboot and other macros are not portable across schedulers.

## Example report

```
jixiq: expression 1: ok - time zones must be explicit or the host clock decides
jixiq: expression 2: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
jixiq: expression 3: warn - some implementations accept seconds as a sixth field and oth
jixiq: expression 4: fix - quiet hours spanning midnight need wrap-around logic
jixiq: expression 5: fix - daylight-saving transitions can skip or repeat a scheduled h
jixiq: expression 6: ok - @reboot and other macros are not portable across schedulers
jixiq: expression 7: fix - time zones must be explicit or the host clock decides
jixiq: expression 8: fix - day-of-month and day-of-week are OR-ed in classic cron, not 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
