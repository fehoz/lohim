# lohim

Need null watch for JSON documents without pulling in a framework? lohim does that one job in plain TypeScript.

lohim: compact json utility for null watch (typescript)


## Links

- [Releases](https://github.com/fehoz/lohim/releases) and [wiki](https://github.com/fehoz/lohim/wiki)

## Install

```sh
npm install github:fehoz/lohim
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx lohim input.json
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--strict", "data.json"]);
console.log(status);
```

Exit status is 0 when every document passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--max N` | stop after N documents |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--stdin` | read from standard input instead of a file |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: a UTF-8 byte order mark before the first brace breaks many strict parsers, and duplicate object keys are legal per RFC 8259 but most parsers keep only the last one.

## Edge cases it handles

- Integers above 2^53 lose precision when parsed as IEEE-754 doubles.
- Key order is not significant, so canonical output needs an explicit sort.
- NaN and Infinity are not valid JSON even though JavaScript can print them.
- Deeply nested arrays can exhaust a recursive parser's stack.

## FAQ

**What about very large inputs?**
It streams documents where the format allows, so memory stays roughly flat.

**Does it change my JSON documents?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Please include the exact input that misbehaves; edge cases are the whole point of this tool.

## Background

A UTF-8 byte order mark before the first brace breaks many strict parsers. Duplicate object keys are legal per RFC 8259 but most parsers keep only the last one. Integers above 2^53 lose precision when parsed as IEEE-754 doubles. Key order is not significant, so canonical output needs an explicit sort. NaN and Infinity are not valid JSON even though JavaScript can print them. Deeply nested arrays can exhaust a recursive parser's stack.

## Example report

```
lohim: document 1: fix - a UTF-8 byte order mark before the first brace breaks many s
lohim: document 2: fix - duplicate object keys are legal per RFC 8259 but most parser
lohim: document 3: fix - integers above 2^53 lose precision when parsed as IEEE-754 d
lohim: document 4: fix - key order is not significant, so canonical output needs an e
lohim: document 5: warn - NaN and Infinity are not valid JSON even though JavaScript c
lohim: document 6: warn - deeply nested arrays can exhaust a recursive parser's stack
lohim: document 7: warn - a UTF-8 byte order mark before the first brace breaks many s
lohim: document 8: warn - duplicate object keys are legal per RFC 8259 but most parser
lohim: document 9: ok - integers above 2^53 lose precision when parsed as IEEE-754 d
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Findings are sorted so output is stable. There is no configuration file, only flags. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
