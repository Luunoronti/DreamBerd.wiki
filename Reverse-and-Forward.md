# Reverse and Forward

DreamBerd has `reverse!` and `forward!` statements.

In this interpreter they affect **execution direction** across the current statement list:

- `reverse!` flips direction (forward → backward, backward → forward)
- `forward!` forces direction to forward

This applies both at the top program level and inside block execution lists.

## Example

```dreamberd
print("A")!
reverse!
print("B")!
print("C")!
```

Roughly, the interpreter walks statements with an index `i`.
- Normally `i += 1`
- After `reverse!`, `i += -1`

## Caveats

- This can easily create infinite ping-pong behavior.
- It’s meant to be weird. It is also a handy tool for experiments and “no-loops” style puzzles.

If you use `reverse?` / `forward?`, it prints a debug line when executed.
