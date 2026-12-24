
# TASK 1 – Diagnose Expressions and Operator Behaviour

## 1.1 Intended Calculation as Named Steps

1. Read distance, passenger category, peak-hour status and concession eligibility.
2. Validate the distance (0–100 km), category (1–3), peak status (0 or 1) and concession value (0 or 1).
3. Select the per-kilometre rate using passenger category and distance band.
4. Calculate base fare = distance × rate.
5. If peak hour is active, calculate surcharge = base fare × 0.20; otherwise surcharge = 0.
6. Calculate subtotal = base fare + surcharge.
7. If the passenger is an eligible student, calculate discount = subtotal × 0.25; otherwise discount = 0.
8. Calculate final fare = subtotal − discount and display the result.

## 1.2 Operators Required

| Operator Category | Operators | Use in this Problem |
|---|---|---|
| Arithmetic | +, -, *, / | Calculate base fare, surcharge, discount and final fare |
| Relational | <, <=, >, >=, ==, != | Check distance bands and valid input ranges |
| Logical | &&, \|\|, ! | Combine validation and eligibility conditions |
| Conditional | ?: | Choose surcharge or discount values |
| Assignment | =, +=, -= | Store and update calculated values |

## 1.3 Expression Precedence and Associativity

| Expression | Predicted Result | Reason |
|---|---|---|
| `10 + 2 * 3` | 16 | Multiplication has higher precedence than addition. |
| `(10 + 2) * 3` | 36 | Parentheses are evaluated first. |
| `20 / 3 * 2` | 12 | Integer division gives 6, then multiplication gives 12. |
| `20 / (3 * 2)` | 3 | Parentheses first: 20 / 6 gives 3 using integer division. |
| `7.0 / 2` | 3.5 | Floating-point division is performed. |

Associativity decides the grouping when operators have the same precedence. For example, subtraction and division are generally left-associative.

`a - b - c` means `(a - b) - c`.

## 1.4 Integer Division and Implicit Type Conversion

Incorrect expression:

```c
int halfRate = 7 / 2;
```

Result: `3`, because both operands are integers.

Correct expression:

```c
double halfRate = 7.0 / 2.0;
```

Result: `3.5`

Example:

```c
double distance = 7.0;
double rate = 3.5;
double fare = distance * rate;
```

For fare calculations, use `float` or `double` variables to avoid losing fractional values through integer division.

Example:

- `7 * (7 / 2)` produces 21.
- `7.0 * (7.0 / 2.0)` produces 24.5.

## 1.5 Undefined or Unsequenced Behaviour

Incorrect expression:

```c
int i = 5;
int result = i++ + ++i;
```

This expression modifies `i` more than once without a valid sequencing order. It results in undefined behaviour in C.

Correct approach:

```c
int i = 5;
int first = i;
i++;
int second = i + 1;
i++;
int result = first + second;
```

The rewritten version uses separate statements, making the order of updates clear.

## 1.6 Compact Expression versus Intermediate Variables

A compact expression may use fewer lines, but intermediate variables make each stage visible and easier to test.

Both approaches require a similar number of arithmetic operations and a small amount of temporary storage.

For a fare calculation, named variables such as:

- `baseFare`
- `surcharge`
- `discount`
- `finalFare`

are recommended because they improve readability, debugging and future tariff changes.

### Conclusion

Operators, precedence and associativity are important in calculating accurate transport fares. Using appropriate data types and intermediate variables helps prevent calculation errors and improves program readability.

