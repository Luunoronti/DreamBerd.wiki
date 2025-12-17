# Values and Types

This interpreter has these runtime types:

## Number
A `double`-like floating point value.

## String
Text values created by `"..."` or `'...'`.

## Boolean (3-state)
Booleans can be:
- `true`
- `false`
- `maybe`

`maybe` is its own literal value (not `undefined`).

## undefined
“Missing” value (e.g. missing array index, missing conditional branch, division by 0, etc.).

## null
Internal “no value” value (used by the evaluator for some statements). You generally won’t write `null` directly in scripts.

## Array
Arrays are **sparse maps** from numeric index (`double`) to `Value`.
- Indices start at `-1` for the first element.
- Missing index returns `undefined`.

## Truthiness

Used by `if` / `while`:

Truthy:
- `true`, `maybe`
- non-zero numbers
- non-empty strings
- arrays with at least one element

Falsy:
- `false`
- `undefined`, `null`
- `0`
- `""` (empty string)
- empty arrays
