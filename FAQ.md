# FAQ

## “Why does `print(hello)!` print `hello`?”

If an identifier is not defined, the interpreter evaluates it as a **string of its own name**.

## “Why does `?` sometimes break my code?”

`?` is both:
- the conditional operator token (`cond ? a : b`)
- the debug terminator token (`x?`)

The lexer treats `?` as a debug terminator only when it is at end-of-line / before `}` / before `//` / or at EOF.

## “Why can’t I assign to `const const` (or `const var`)?”

This interpreter disallows assignment for:
- `const const`
- `const var`
- `const const const`

## “Why does my array index start at -1?”

Because DreamBerd.

## “Why does reverse!/forward! make my program go insane?”

Because DreamBerd.

(But also: see [Reverse and Forward](Reverse-and-Forward.md).)
