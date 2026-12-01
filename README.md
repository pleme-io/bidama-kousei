# bidama-kousei

kousei (構成): composition — a system declared entry by entry: checks, field tables, entries, `off` (declared and configured off), `tune` (fields laid over an entry), duplicate refusal, and `judge` into accepted, off and refusals, each refusal a kyohi refusal scoped to its entry

kousei (構成): a blue bidama: composition — a system declared entry by entry

## Use

In a project's Bluefile:

```
source("bidama-kousei", "github:pleme-io/bidama-kousei", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("kousei", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/kousei/kousei.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/kousei` with its history.
