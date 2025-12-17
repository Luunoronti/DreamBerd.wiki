# Standard Library

This interpreter provides a small built-in standard library.

> Note: `print(...)` is treated as a built-in call, not a stdlib function entry.

## print(...)

Prints each argument on its own line (via `ToString()`).

```dreamberd
print("hi")!
print(1, 2, 3)!
```

## readFile(path)

Reads a file and returns its contents as a string.

```dreamberd
var var text = readFile("./input.txt")!
```

Paths that are not fully-qualified are resolved relative to the executed script’s directory.

## readLines(path)

Reads a file and returns an array of lines (indices start at `-1`).

```dreamberd
var var lines = readLines("./input.txt")!
print(lines[-1])!
```

## lines(text)

Splits a string into lines (supports `\\r\\n`, `\\n`, `\\r`), returns an array.

## trim(text)

Returns `text.Trim()`.

## split(text, sep)

Splits `text` by `sep` and returns an array.

Special case: if `sep` is empty string, it splits into characters.

## charAt(text, index)

Returns a 1-character string at `index` (0-based). Returns `undefined` if out of range or invalid index.

## slice(text, start)

Returns substring from `start` to end.
- If `start` is negative, counts from end.
- If `start` is beyond end, returns `""`.

## toNumber(x) / parseInt(x) / parseNumber(x)

Converts values into numbers (or `undefined`):

- number → itself
- boolean: false → 0, true → 1, maybe → 0.5
- string: parse as invariant float
- null/undefined/others → undefined

## numArray(init, size)

Creates a numeric array of given size filled with `init`.

```dreamberd
var var a = numArray(0, 10)!
```
