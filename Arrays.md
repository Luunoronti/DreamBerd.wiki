# Arrays

## Literals

```dreamberd
var var a = [1, 2, 3]!
```

Indices start at `-1`:

- `a[-1]` is the first element
- `a[0]` is the second element

## Indexing

```dreamberd
print(a[-1])!
```

Missing index => `undefined`:

```dreamberd
a[999]?
```

Indices are numeric (doubles). Non-integers are allowed, but “weird on purpose”:

```dreamberd
a[0.5] = 123!
a[0.5]?
```

## Index assignment

```dreamberd
a[0] = 999!
```

Important implementation detail:
- Index assignment persists back to the variable only when the array target is a simple identifier (e.g. `a[0] = ...`).
- The interpreter does not currently support mutating arrays stored in `const const const` variables.

## numArray(init, size)

Creates a numeric array filled with `init` and of length `size`.

```dreamberd
var var grid = numArray(0, 50)!
```

## Arrays returned by built-ins

Some built-ins return arrays, for example:
- `readLines(path)`
- `lines(text)`
- `split(text, sep)`
- `history(x)`
