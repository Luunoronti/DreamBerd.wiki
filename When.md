# when(...)

`when (condition) body` registers a subscription that may execute later when variables change.

## Syntax

Body can be a block or a single expression statement:

```dreamberd
when (x > 3) { print("hi")! }!
when (x > 3) print("hi")!
```

## When does it run?

The interpreter collects variable dependencies from the condition.
Whenever any of those variables changes, the subscription condition is re-evaluated.
If it is truthy, the body is executed.

Special case:
- If the condition contains **no variable references** (e.g. `when (true)`), it subscribes to a wildcard “any mutation”.

## Non-recursive dispatch

Subscriptions are dispatched through an internal queue, so that a subscription mutating a variable does not cause recursive re-entry.
