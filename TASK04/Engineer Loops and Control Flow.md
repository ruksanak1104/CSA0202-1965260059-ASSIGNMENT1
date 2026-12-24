
# Task 4: Loops and Control Flow

## 4.1 Choosing for, while and do-while

| Loop | Use in This Workflow | Justification |
|---|---|---|
| `for` | Process a known number of records or run a fixed number of test cases. | The number of repetitions is known before the loop begins. |
| `while` | Read trip records until the sentinel distance -1 is entered. | The number of records is not known in advance. |
| `do-while` | Display a menu at least once and repeat while the user chooses to continue. | The menu must appear at least once before the condition is checked. |

### Explanation

- **for loop:** Used when the number of repetitions is already known.
- **while loop:** Used when the number of repetitions is not known in advance.
- **do-while loop:** Executes at least once before checking the condition.

---

## 4.2 Pseudocode

```text
START

totalFare = 0
validCount = 0

REPEAT

    Read distance, category, peak, concession

    IF distance is -1
        EXIT loop
    END IF

    IF record is malformed
        Display error
        CONTINUE to next record
    END IF

    IF any value is outside its valid range
        Display invalid record
        CONTINUE to next record
    END IF

    Calculate rate, base fare, surcharge and discount

    Add final fare to totalFare

    Increase validCount

UNTIL sentinel is entered

Display validCount and totalFare

STOP
```

---

## 4.3 C Implementation: Batch Processing with Sentinel

### C Program

```c
#include <stdio.h>

double getRate(int category, double distance)
{
    int band = (distance <= 5.0) ? 0 :
               (distance <= 15.0) ? 1 : 2;

    const double rates[3][3] = {
        {4.0, 3.5, 3.0},   /* Student */
        {6.0, 5.5, 5.0},   /* Staff */
        {8.0, 7.5, 7.0}    /* Visitor */
    };

    return rates[category - 1][band];
}

int main(void)
{
    double distance, rate, base, surcharge, discount, fare;
    int category, peak, concession;

    double totalFare = 0.0;
    int validCount = 0;

    printf("Enter: distance category peak concession\n");
    printf("Use -1 as distance to finish.\n");

    while (1)
    {
        int items = scanf("%lf", &distance);

        if (items == EOF)
            break;

        if (items != 1)
        {
            printf("Malformed distance input. Stopping batch.\n");
            break;
        }

        if (distance == -1.0)
            break;

        if (scanf("%d %d %d", &category, &peak, &concession) != 3)
        {
            printf("Malformed record. Stopping batch.\n");
            break;
        }

        if (distance < 0.0 || distance > 100.0 ||
            category < 1 || category > 3 ||
            (peak != 0 && peak != 1) ||
            (concession != 0 && concession != 1))
        {
            printf("Invalid record skipped.\n");
            continue;
        }

        if (concession == 1 && category != 1)
        {
            printf("Only students can claim concession. Record skipped.\n");
            continue;
        }

        rate = getRate(category, distance);

        base = distance * rate;

        surcharge = (peak == 1) ? base * 0.20 : 0.0;

        fare = base + surcharge;

        discount = (concession == 1) ? fare * 0.25 : 0.0;

        fare = fare - discount;

        totalFare += fare;

        validCount++;

        printf("Fare = Rs. %.2f\n", fare);
    }

    printf("Valid records = %d\n", validCount);
    printf("Total fare = Rs. %.2f\n", totalFare);

    return 0;
}
```

---

## 4.4 Sample Input and Output

### Sample Input

Each record follows this format:

`distance category peak concession`

```text
4 1 0 1
8 2 1 0
20 3 0 0
-1
```

### Expected Output

```text
Enter: distance category peak concession
Use -1 as distance to finish.
Fare = Rs. 12.00
Fare = Rs. 52.80
Fare = Rs. 140.00
Valid records = 3
Total fare = Rs. 204.80
```

### Calculation

**Record 1: Student**

- Base fare = 4 × 4 = ₹16
- Student discount = 25%
- Final fare = ₹12.00

**Record 2: Staff**

- Base fare = 8 × 5.5 = ₹44
- Peak surcharge = 20%
- Final fare = ₹52.80

**Record 3: Visitor**

- Base fare = 20 × 7 = ₹140
- No surcharge or discount
- Final fare = ₹140.00

**Total fare = ₹204.80**

---

## 4.5 Loop Trace for the Sample

| Iteration | Record | Action | Valid Count | Running Total |
|---|---|---|---|---|
| 1 | 4 1 0 1 | Valid; ₹12.00 added | 1 | ₹12.00 |
| 2 | 8 2 1 0 | Valid; ₹52.80 added | 2 | ₹64.80 |
| 3 | 20 3 0 0 | Valid; ₹140.00 added | 3 | ₹204.80 |
| 4 | -1 | Sentinel; exits loop | 3 | ₹204.80 |

### Explanation

The `while` loop reads four distance values. Three records are processed, and the fourth value (-1) is the sentinel that terminates the loop.

The valid-record count is updated three times.

---

## 4.6 Empty, Normal and Malformed Input Tests

| Test | Input | Expected Behaviour |
|---|---|---|
| Empty batch | `-1` | No records processed; count = 0 and total = ₹0.00. |
| Normal batch | Three valid records followed by -1 | All valid fares are calculated and totalled. |
| Invalid value | `105 2 0 0` | Record is rejected because distance is above 100 km. |
| Invalid concession | `8 2 0 1` | Record is rejected because only students can claim concession. |
| Malformed record | `8 two 1 0` | Program reports malformed input and stops the batch safely. |

### Explanation

A sentinel loop is suitable when the number of records is unknown. It can also represent an empty batch immediately.

A known-count loop is useful when the exact number of records is supplied first. Malformed input must be detected to prevent incorrect processing.

---

## 4.7 Loop-Based Solution Versus goto

A `goto` statement can jump to a label for validation or repetition. However, frequent jumps make the program difficult to understand and maintain.

Loops such as `while`, `for` and `do-while` express repetition directly.

### Advantages of Loops

- Easier to read and understand.
- Simpler to test and debug.
- Better control over repetition.
- Easier to maintain.
- More structured program flow.

### Conclusion

Loops are generally better than frequent `goto` statements because they provide structured control flow. The `while` loop is suitable for this batch-processing program because the number of records is unknown and processing continues until the sentinel value -1 is entered.

