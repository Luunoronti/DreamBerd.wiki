# Control Flow

## Blocks

`{ ... }` is a block statement and creates a new variable scope.

```dreamberd
{
    print("inside")!
}!
```

## if / else / idk

```dreamberd
if (cond) statement
idk statement
else statement!
```

Notes:
- `idk` runs only when `cond` evaluates to boolean `maybe`.
- For non-boolean values, truthiness rules apply and `idk` is ignored.

```dreamberd
var var x = maybe!

if (x) {
    print("then")!
} idk {
    print("idk")!
} else {
    print("else")!
}!
```

## while / break / continue (extension)

Upstream DreamBerd famously says “no loops”. This interpreter currently includes a normal `while` loop:

```dreamberd
var var i = 0!
while (i < 3) {
    print(i)!
    i = i + 1!
}!
```

`break!` exits the nearest loop, `continue!` skips to the next iteration.
Using them outside a `while` is an error.

## return

Only valid inside a function call:

```dreamberd
function f() => {
    return 123!
}!
```
