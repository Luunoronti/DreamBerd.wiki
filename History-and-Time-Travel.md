# History / previous / next

Every variable stored in the normal variable store maintains a history of assigned values.

## history(x)

Returns an array of historical values (indices start at `-1`):

```dreamberd
var var x = 1!
x = 2!
x = 3!

var var h = history(x)!
print(h[-1])! // 1
print(h[0])!  // 2
print(h[1])!  // 3
```

## previous(x) / next(x)

These move the “current” history pointer and return the new current value.

```dreamberd
var var x = 1!
x = 2!
x = 3!

previous(x)?
previous(x)?
next(x)?
```

If history can’t move (e.g. already at the oldest), it returns `undefined`.

## Debug terminator `?` and history

When you write `x?` and `x` is an identifier with history,
the debug output prints the full `history(x)` plus the current index/value.
