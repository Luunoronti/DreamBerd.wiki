# Operators and Expressions

## Arithmetic
- `+` add / concat
- `-` subtract
- `*` multiply
- `/` divide

Notes:
- `a + b` does numeric add when both sides are numbers; otherwise it concatenates strings via `ToString()`.
- Division by 0 yields `undefined`.

## Unary
- `-x` numeric negation

## Comparisons
- `<`, `<=`, `>`, `>=` (numeric comparisons)

## Equality (three levels)

- `==`  “very loose”: compares `ToString()` **exactly**
- `===` “loose”: tries numeric conversion for both sides
- `====` “strict”: types must match; arrays compare by reference

Examples:

```dreamberd
print(1 == "1")!     // true  (string "1" vs string "1")
print(1 === "1")!    // true  (numeric compare)
print(1 ==== "1")!   // false (type mismatch)
```

## Conditional operator (4-branch)

Syntax starts with the **true branch** and then optional branches:

```dreamberd
cond ? whenTrue
     : whenFalse
     :: whenMaybe
     ::: whenUndefined!
```

Rules in this interpreter:
- `whenTrue` is required.
- `:`, `::`, and `:::` branches are optional.
- The optional branches can appear in any order.
- Missing branch => `undefined`.

## Precedence and parentheses

This interpreter uses classic precedence and normal parentheses:

- parentheses `(...)` group expressions
- `*` and `/` before `+` and `-`
- comparisons before equality
- conditional operator `? :` is lower-precedence than arithmetic/comparison

Upstream DreamBerd has meme rules about parentheses and whitespace precedence; those are **not** implemented here.
