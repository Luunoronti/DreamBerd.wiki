# delete

`delete` deletes a **primitive value** (number, string, boolean).

After a value is deleted, evaluating that value again throws an error.

## Examples

```dreamberd
delete 123!
print(123)!      // error: value '123' has been deleted
```

```dreamberd
delete "hi"!
print("hi")!     // error
```

```dreamberd
delete maybe!
maybe?           // error
```

## What delete is NOT

- It does not delete variable names (`delete x` deletes the current value of `x`, not the variable binding).
- It does not delete arrays or other non-primitive values (that’s an error).
