
# Task 5: Testing, Measurement and Recommendation

## 5.1 Branch-Oriented Test Suite

The following test cases are designed to test different branches, conditions and exit points in the passenger fare calculation program.

| Test ID | Input / Condition | Branch or Exit Covered | Expected Result |
|---|---|---|---|
| T1 | Distance = -1 | Sentinel loop exit | Stop processing; zero records if first input. |
| T2 | Distance = -0.5 | Negative distance validation | Reject record. |
| T3 | Distance = 0, Student, Off-peak, No concession | Short band lower boundary | Valid; fare ₹0.00. |
| T4 | Distance = 5 | Short band upper boundary | Short rate used. |
| T5 | Distance = 5.01 | Medium band lower side | Medium rate used. |
| T6 | Distance = 15 | Medium band upper boundary | Medium rate used. |
| T7 | Distance = 15.01 | Long band lower side | Long rate used. |
| T8 | Distance = 100 | Maximum valid distance | Valid long-band fare. |
| T9 | Distance = 100.01 | Above-maximum validation | Reject record. |
| T10 | Category = 0 or 4 | Invalid category branch | Reject record. |
| T11 | Peak = 1 | Peak surcharge branch | Add 20% surcharge. |
| T12 | Peak = 0 | Off-peak branch | No surcharge. |
| T13 | Student concession = 1 | Concession branch | Apply 25% discount. |
| T14 | Staff concession = 1 | Ineligible concession branch | Reject record. |
| T15 | Malformed text input | Input parsing failure | Report malformed input and stop. |

### Explanation

Branch-oriented testing checks whether every important decision and condition in the program works correctly.

It includes:
- Valid and invalid distances.
- Different passenger categories.
- Peak and off-peak conditions.
- Student concession eligibility.
- Sentinel loop termination.
- Malformed input handling.

---

## 5.2 Instrumentation Approach

Instrumentation means adding counters to a program to measure its execution and understand how many times certain operations occur.

### Counters Used

- `conditionChecks`: Counts condition evaluations.
- `loopIterations`: Counts the number of loop iterations.
- `validationCalls`: Counts calls to the validation function.
- `acceptedRecords`: Counts successfully processed records.
- `rejectedRecords`: Counts rejected records.

### Example Instrumentation Code

```c
int conditionChecks = 0;
int loopIterations = 0;
int validationCalls = 0;

while (1)
{
    loopIterations++;

    /* Read a record here */

    validationCalls++;

    conditionChecks++;

    if (distance < 0.0 || distance > 100.0)
    {
        /* Reject record */
    }

    /* Increment conditionChecks before each
       additional condition being measured. */
}
```

### Explanation

Counters help measure how frequently different parts of a program are executed.

They are useful for testing, debugging and understanding program performance.

---

## 5.3 Compare Two Control-Flow Designs

Two different approaches can be used for selecting passenger fare rates.

### Design A: Else-If Ladder

- Uses an `else-if` ladder to select the distance band.
- Uses nested `if` or `switch` statements to select passenger rates.
- Makes each decision branch explicit.

### Design B: Lookup Table

- Uses a two-dimensional array to store passenger rates.
- Selects the rate using passenger category and distance band indexes.
- Makes tariff updates easier because values are stored in one place.

### Comparison

| Measure | Design A: Else-If Selection | Design B: Lookup Table |
|---|---|---|
| Distance-band selection | Up to 2 relational comparisons for valid distances. | Up to 2 relational comparisons to calculate band index. |
| Rate selection | Branch through category conditions. | One array access after category and band validation. |
| Extra storage | A few scalar variables. | Small fixed 3 × 3 rate array. |
| Tariff update | Edit rate assignments in branches. | Edit table values. |
| Readability | Clear for a small number of rules. | Compact when many categories or bands exist. |

### Explanation

Both designs can calculate fares correctly.

The lookup table is easier to maintain when many tariff values need to be changed. The else-if approach makes individual decision branches easier to understand.

---

## 5.4 Example Operation-Count Comparison

The following is a hand-counted illustration for the same three valid records used in Task 4.

It counts the distance comparisons required to identify the distance band, not the actual CPU execution time.

| Record Distance | Else-If Band Checks | Lookup-Table Band-Index Checks |
|---|---|---|
| 4 km | 1 (distance <= 5 is true) | 1 (distance <= 5 is true) |
| 8 km | 2 (<= 5 false, <= 15 true) | 2 (<= 5 false, <= 15 true) |
| 20 km | 2 (<= 5 false, <= 15 false) | 2 (<= 5 false, <= 15 false) |
| **Total** | **5** | **5** |

### Explanation

Both designs perform five distance comparisons for these three records.

The lookup-table design reduces branching during rate selection, but both approaches still require input validation and category checking.

For this small workload, the main advantage of the lookup table is maintainability rather than a guaranteed speed increase.

---

## 5.5 Recommendation

I recommend validating all input fields first, using an else-if ladder to classify distance bands, and using a lookup table for the rates.

### Reasons for This Recommendation

1. Avoids overlapping distance ranges.
2. Keeps tariff values in one place.
3. Makes future changes easier.
4. Improves program readability.
5. Supports easier testing and maintenance.
6. Helps handle invalid inputs safely.

The branch-oriented test cases cover valid boundaries, invalid values, concession rules, peak-hour logic and loop exits.

The sample operation count shows that both rate-selection strategies are efficient for a small dataset. Therefore, clarity and ease of maintenance are the stronger reasons for choosing the lookup table.

---

## 5.6 Condition Ordering and Side Effects

When using logical operators such as `&&`, place a safe and inexpensive validation check first if it can prevent an unnecessary or unsafe later check.

### Example

```c
if (ptr != NULL && *ptr > 0)
{
    printf("Valid data\n");
}
```

In this example:
- The first condition checks whether the pointer is not NULL.
- If the pointer is NULL, the second condition is skipped.
- This prevents accessing invalid pointer data.

### Important Points

- Do not reorder conditions if doing so changes the required behaviour.
- Avoid placing audit logging or other side effects inside conditions.
- Short-circuit evaluation may skip the right-hand expression.
- Use a separate statement when an action must always occur.

### Conclusion

Testing and measurement help identify errors and improve program quality. Branch-oriented test cases ensure that different conditions are checked, while instrumentation counters help measure program execution.

Using input validation, structured control flow and lookup tables makes the passenger fare calculation program easier to understand, test and maintain.

