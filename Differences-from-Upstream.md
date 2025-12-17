# Differences from Upstream Spec

Upstream spec/README: https://github.com/TodePond/GulfOfMexico

This interpreter is intentionally “practical-first” in some areas, and not yet compatible with some of the upstream meme rules.

## Big intentional differences

- We currently implement a normal `while` loop (`break`, `continue`) even though the spec says “no loops”.
- Parentheses `(...)` behave normally (upstream: “parentheses do nothing”).
- Operator precedence is classic (upstream: “significant whitespace” precedence).
- Indentation is not enforced (upstream: strict 3-space / -3-space indentation rules).

## Missing / not implemented yet

- `;` as a “not” operator
- Emoji identifiers / empty identifiers / keyword identifiers / full “number naming”
- AQMI / AI / Copilot gag-features
- Deleting keywords/paradigms (`delete delete`, `delete class`, ...)

For a detailed checklist of “implemented / partial / missing” see:
- [features_en.md](../../features_en.md)
