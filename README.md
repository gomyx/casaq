# casaq

I wrote casaq after the third time doc end in YAML documents broke a release; it is one TypeScript file.

casaq - doc end for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/casaq/releases) and [wiki](https://github.com/gomyx/casaq/wiki)

## Motivation

The short version: tabs are not allowed for indentation, only spaces. Also, a document can hold several streams separated by ---.

## Running it

```sh
npx casaq sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:gomyx/casaq
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--limit N` | inspect at most N documents |
| `--fail-fast` | stop at the first finding |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. A document can hold several streams separated by ---. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
casaq [repair] document #1: tabs are not allowed for indentation, only spaces
casaq [repair] document #2: a document can hold several streams separated by ---
casaq [repair] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
casaq [pass] document #4: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
casaq [pass] document #5: anchors and aliases can expand exponentially (the billion la
casaq [pass] document #6: the Norway problem: unquoted NO, off and y become booleans u
casaq [pass] document #7: tabs are not allowed for indentation, only spaces
casaq [pass] document #8: a document can hold several streams separated by ---
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

casaq only handles doc end for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
