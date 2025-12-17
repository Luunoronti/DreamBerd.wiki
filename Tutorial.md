# Tutorial

A quick “learn by doing” intro, using the features that exist **in this interpreter** today.

> Tip: statements usually end with `!`.  
> Use `?` to debug-print the value of an expression.

---

## 1) Printing

```dreamberd
print("Hello")!
print(123)!
```

If you reference an *undefined identifier*, it evaluates to a **string of its own name**:

```dreamberd
print(hello)!   // prints: hello
```

---

## 2) Variables

Declarations use **two keywords**: `const` and/or `var`.

```dreamberd
const const a = 10!
var var b = 20!
b = b + 1!
b?            // debug prints: [DEBUG] 21
```

`const const const` creates a global “super-const” binding:

```dreamberd
const const const PI = 3.14159!
```

---

## 3) Booleans + maybe

DreamBerd has a 3-state boolean: `true`, `false`, `maybe`.

```dreamberd
var var mood = maybe!
mood?
```

Truthiness:
- `true` and `maybe` are truthy
- `false`, `undefined`, `null`, `0`, empty string are falsy

---

## 4) if / else / idk

`idk` runs when the condition is **boolean** `maybe`.

```dreamberd
var var x = maybe!

if (x) {
    print("then")!
} idk {
    print("idk branch (maybe)")!
} else {
    print("else")!
}!
```

---

## 5) Functions

Two forms:
- `=> { ... }` block body
- `=> expr` expression body (implicitly `return expr`)

```dreamberd
function add(a, b) => a + b!
print(add(2, 3))!   // 5
```

Recursion works:

```dreamberd
function fact(n) => {
    if (n ==== 0) return 1!
    return n * fact(n - 1)!
}!
print(fact(5))! // 120
```

---

## 6) Arrays (indices start at -1)

```dreamberd
var var arr = [10, 20, 30]!
print(arr[-1])!  // 10
print(arr[0])!   // 20
print(arr[1])!   // 30
```

Missing index = `undefined`:

```dreamberd
arr[999]?
```

You can assign by index:

```dreamberd
arr[0] = 999!
print(arr[0])! // 999
```

Create a sized numeric array:

```dreamberd
var var grid = numArray(0, 50)!
```

---

## 7) Conditional operator with 4 branches

```dreamberd
var var b = maybe!

var var v =
    b ? 1
    : 2
    :: 3
    ::: 4!

v?
```

In this interpreter, the extra branches are optional (and can appear in any order):
- `:` for false
- `::` for maybe
- `:::` for undefined

Missing branch => `undefined`.

---

## 8) Lifetimes + overloading

You can give variables a lifetime: `<N>` lines, `<N s>` seconds, `<Infinity>`.

```dreamberd
var var x<2> = 10!!   // priority = 2
var var x = 1!        // priority = 1

print(x)!             // 10 (higher priority)

// after ~2 statement steps, x<2> expires and x becomes 1
```

Overloading priority is controlled by the number of `!` on the declaration.

---

## 9) when(...) subscriptions

`when (condition) { ... }` registers a subscription.
It re-runs when variables used in `condition` change.

```dreamberd
var var n = 0!

when (n > 3) {
    print("n is big now")!
}!

n = 1!
n = 4!   // triggers subscription
```

---

## 10) reverse! / forward!

These change the execution direction through the statement list.

```dreamberd
print("A")!
reverse!
print("B")!
print("C")!
```

This is intentionally weird. See: [Reverse and Forward](Reverse-and-Forward.md).
