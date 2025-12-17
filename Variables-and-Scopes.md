# Variables and Scopes

## Declaration forms

Declarations always use **two keywords**:

- `const const`  (not assignable)
- `const var`    (not assignable in this interpreter)
- `var const`    (assignable in this interpreter)
- `var var`      (assignable)

```dreamberd
const const a = 1!
var var b = 2!
b = 3!
```

### const const const

`const const const` defines a global binding stored in a separate “super-const” store.

```dreamberd
const const const X = 123!
```

- Assigning to `X` is an error.
- In name resolution, `const const const` beats normal variables (except function-locals, which are checked first).

## Assignments

```dreamberd
var var x = 1!
x = 2!
```

Attempting to assign to `const const` or `const var` throws an error.

## Block scope

Blocks `{ ... }` create a new scope:

```dreamberd
var var x = 1!
{
    var var x = 999!
    print(x)! // 999
}!
print(x)!     // 1
```

## Undefined identifiers become strings

If an identifier is not found in locals, the const-store, or variables, it evaluates to a string of its own name:

```dreamberd
print(hello)! // prints "hello"
```
