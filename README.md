# bawoc

bawoc is a TypeScript utility that inspects DNS records for soa timers issues and returns a precise exit code.

bawoc - soa timers for DNS records, in TypeScript

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Getting it

```sh
npm install github:gomyx/bawoc
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx bawoc sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, a CNAME cannot coexist with other records at the same name.

## What it catches

- Wildcard records do not match names that exist with other types.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name. Wildcard records do not match names that exist with other types. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. SPF allows at most 10 DNS lookups during evaluation.

## Sample output

```
bawoc [pass] record #1: TXT records longer than 255 bytes are split into several str
bawoc [repair] record #2: a CNAME cannot coexist with other records at the same name
bawoc [note] record #3: wildcard records do not match names that exist with other ty
bawoc [note] record #4: TTLs are cached by resolvers, so lowering one takes effect o
bawoc [repair] record #5: trailing dots make a name absolute; without one it may be co
bawoc [pass] record #6: SPF allows at most 10 DNS lookups during evaluation
bawoc [pass] record #7: TXT records longer than 255 bytes are split into several str
bawoc [repair] record #8: a CNAME cannot coexist with other records at the same name
bawoc [note] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- main: work in progress.
