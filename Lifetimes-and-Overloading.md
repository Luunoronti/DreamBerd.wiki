# Lifetimes and Overloading

DreamBerd allows multiple declarations of the same name in a scope (“overloading”), and also allows declarations to expire.

## Lifetime syntax

After the variable name you can add a lifetime in `<...>`:

- `<N>` — in “statement lines” (statement index steps)
- `<N s>` — in seconds
- `<Infinity>` — never expires

Examples:

```dreamberd
var var x<3> = 10!
var var y<2 s> = 5!
var var z<Infinity> = 1!
```

## Overloading and priority

If you declare the same name multiple times in a scope, the active declaration is selected by:

1) Highest **priority**  
2) If tied: newest declaration

Priority comes from the number of trailing `!` on the declaration:

```dreamberd
var var x = 1!      // priority 1
var var x = 2!!!    // priority 3

print(x)!           // 2
```

When a higher-priority declaration expires, the interpreter “falls back” to the best remaining overload.
