# Lexical Syntax

## Whitespace

In this interpreter, whitespace is **not significant** (no indentation rules, no whitespace-math).

## Comments

Only **line comments** exist:

```dreamberd
// this is a comment
```

## Identifiers

- Start: letter, `_`, `$`
- Continue: letters, digits, `_`, `$`

Emoji identifiers and full “number naming” are **not** implemented.

## Keywords

Reserved keywords in this interpreter:

`const`, `var`, `if`, `else`, `idk`, `while`, `break`, `continue`, `return`, `when`, `delete`, `reverse`, `forward`

Function keywords are *not* tokens; they are recognized as identifiers with special names:

`function`, `func`, `fun`, `fn`, `functi`, `f`

## Literals

- Numbers: `123`, `3.14`
- Strings: `"text"` or `'text'`
- Booleans: `true`, `false`, `maybe`
- `undefined`

Note: `null` exists as an internal runtime value (e.g. “no meaningful value”), but there is no `null` literal token.

## Statement terminators: `!` and `?`

Most statements end with `!`:

```dreamberd
var var x = 1!
x = x + 1!
print(x)!
```

`?` is a **debug terminator**:

```dreamberd
x?
```

Important lexer rule: `?` is treated as a terminator only when it is at end-of-line / before `}` / before `//` / or at EOF.  
Otherwise it is the `?` token for the conditional operator.

Examples:

```dreamberd
x?          // debug terminator
x ? 1 : 2!  // conditional operator
```
