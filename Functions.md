# Functions

## Declaration

Function keyword variants:

`function`, `func`, `fun`, `fn`, `functi`, `f`

Two body forms exist:

### Expression body
`=> expr` is treated like `return expr`.

```dreamberd
function add(a, b) => a + b!
```

### Block body
`=> { ... }` can contain statements and explicit returns.

```dreamberd
function twice(x) => {
    return x * 2!
}!
```

## Calls

```dreamberd
print(add(2, 3))!
```

## Locals and shadowing

Function parameters and locals live in a function-local scope that is checked before global variables and `const const const`.

## Recursion

Recursion works as expected (until you hit the host stack limit).

```dreamberd
function fact(n) => {
    if (n ==== 0) return 1!
    return n * fact(n - 1)!
}!
```
