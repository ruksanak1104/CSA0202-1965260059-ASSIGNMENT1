
# Task 3: Short-Circuit and Bitwise Operations

## 3.1 Logical Conditions and Short-Circuit Evaluation

The `&&` operator stops evaluating when its left operand is false. The `||` operator stops evaluating when its left operand is true. This is called **short-circuit evaluation**.

### C Program

```c
#include <stdio.h>

int calls = 0;

int checkStatus(void)
{
    calls++;
    return 1;
}

int main(void)
{
    int authorised = 0;
    int vehicleReady = 1;

    if (authorised && checkStatus())
    {
        printf("Access allowed\n");
    }

    printf("Calls after && = %d\n", calls);

    if (vehicleReady || checkStatus())
    {
        printf("Vehicle condition accepted\n");
    }

    printf("Calls after || = %d\n", calls);

    return 0;
}
```

### Expected Output

```text
Calls after && = 0
Vehicle condition accepted
Calls after || = 0
```

### Explanation

- In the first condition, `authorised` is false (0), so `checkStatus()` is skipped.
- In the second condition, `vehicleReady` is true (1), so the right operand is skipped.
- Therefore, the function is not called in either condition.

---

## 3.2 Compare Logical and Bitwise Operators

| Logical Operators | Bitwise Operators |
|---|---|
| `&&` and `||` operate on logical conditions. | `&` and `|` operate on individual bits. |
| Produce a result of 0 or 1. | Produce an integer bitwise result. |
| Can perform short-circuit evaluation. | Evaluate both operands. |
| Used for conditions and validation. | Used for flags, masks and low-level operations. |

### Explanation

Logical operators are mainly used for decision-making and checking conditions. Bitwise operators work directly on individual bits of integer values.

Logical operators may skip the second operand during short-circuit evaluation, whereas bitwise operators evaluate both operands.

---

## 3.3 Five Warning Flags Using Bits

Bit flags allow multiple warning conditions to be stored in a single integer variable.

### Warning Flag Definitions

| Flag | Bit Mask | Meaning |
|---|---|---|
| LOW_FUEL | `1u << 0` (00001) | Low fuel warning |
| ENGINE | `1u << 1` (00010) | Engine warning |
| DOOR | `1u << 2` (00100) | Door open warning |
| TYRE | `1u << 3` (01000) | Tyre warning |
| OVERHEAT | `1u << 4` (10000) | Overheating warning |

### C Program

```c
#include <stdio.h>

#define LOW_FUEL  (1u << 0)
#define ENGINE    (1u << 1)
#define DOOR      (1u << 2)
#define TYRE      (1u << 3)
#define OVERHEAT  (1u << 4)

int main(void)
{
    unsigned int flags = 0u;

    flags |= LOW_FUEL;       /* Set low-fuel flag */
    flags |= DOOR;           /* Set door flag */
    flags &= ~LOW_FUEL;      /* Clear low-fuel flag */
    flags ^= TYRE;           /* Toggle tyre flag */

    if (flags & DOOR)        /* Test door flag */
        printf("Door warning is ON\n");

    printf("Register value = %u\n", flags);

    return 0;
}
```

---

## 3.4 Predicted Register Trace

| Operation | Binary Value | Decimal Value |
|---|---|---|
| Initial flags = 0 | 00000 | 0 |
| Set LOW_FUEL | 00001 | 1 |
| Set DOOR | 00101 | 5 |
| Clear LOW_FUEL | 00100 | 4 |
| Toggle TYRE | 01100 | 12 |
| Test DOOR | 00100 | 4 (True) |

### Expected Output

```text
Door warning is ON
Register value = 12
```

### Explanation

- `|=` is used to set a bit.
- `&= ~` is used to clear a bit.
- `^=` is used to toggle a bit.
- `&` is used to test whether a particular bit is set.

Unsigned integer types are suitable for bit flags. The `u` suffix makes constants unsigned. Parentheses around shifts and masks improve readability.

---

## 3.5 Bit Flags Versus Boolean Array

### Bit Flags

- Store several true/false states compactly in one integer.
- Set, clear, toggle and test operations are efficient.
- Suitable for compact status registers and hardware-related applications.

### Boolean Array

- Stores individual true/false values in an array.
- Easier to understand when working with many flags.
- Useful when flags are accessed using array indexes.
- Generally requires more memory than compact bit flags.

### Conclusion

Bit flags are useful when memory efficiency and low-level bit operations are important. Boolean arrays are easier to understand and manage in beginner-level applications. The choice depends on the requirements of the program.

