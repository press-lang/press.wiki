# Operators

## Binary operators

| Operators | Precedence | Associativity |
|-----------|------------|---------------|
| `*` `/` | 2 (tightest) | left |
| `+` `-` | 1 | left |
| `==` `!=` `<` `<=` `>` `>=` | 0 (loosest) | left |

Examples:

```
1 + 2 * 3        # 7
(x + 1) / 2
x < 10
1 > 2 - 1        # reads as 1 > (2 - 1)
```

## Unary minus

`-x` negates a value. Unary minus binds tighter than every binary operator. It accepts another `-`, a literal, a name, or a parenthesized expression or block:

```
-x
--3
- 3
-(a + b)
```

Numeric negation of a plain literal like `-7` is also parsed directly as a number.

## Types

Arithmetic and comparisons operate on numbers. The static type checker rejects non-numeric operands, except values typed `any` (such as foreign-call results), which act as wildcards.

Comparison operators return a boolean. Arithmetic operators return a number.

## Interpreter note

The interpreter converts operands with `to_f64`: booleans become `1` or `0`, null becomes `0`, strings become `0`, arrays and objects become their length. Compiled programs reject those operand types at type-check time.
