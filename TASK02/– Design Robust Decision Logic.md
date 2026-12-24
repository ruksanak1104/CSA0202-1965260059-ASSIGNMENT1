
# TASK 2 – Design Robust Decision Logic

## 2.1 Else-if Ladder Design

The distance band is a relational range, so an else-if ladder is suitable. The passenger category can then be checked inside each band.

### C Code

```c
if (distance < 0 || distance > 100) {
    printf("Invalid distance");
} 
else if (category < 1 || category > 3) {
    printf("Invalid passenger category");
} 
else if (distance <= 5) {
    if (category == 1) rate = 4.0;
    else if (category == 2) rate = 6.0;
    else rate = 8.0;
} 
else if (distance <= 15) {
    if (category == 1) rate = 3.5;
    else if (category == 2) rate = 5.5;
    else rate = 7.5;
} 
else {
    if (category == 1) rate = 3.0;
    else if (category == 2) rate = 5.0;
    else rate = 7.0;
}
```

## 2.2 Switch-Based Design Where Suitable

A switch is suitable for fixed passenger category values 1, 2 and 3. It is not suitable for checking arbitrary relational ranges such as distance <= 5 or distance <= 15.

### C Code

```c
switch (category) {
    case 1:
        /* Student */
        if (distance <= 5) rate = 4.0;
        else if (distance <= 15) rate = 3.5;
        else rate = 3.0;
        break;

    case 2:
        /* Staff */
        if (distance <= 5) rate = 6.0;
        else if (distance <= 15) rate = 5.5;
        else rate = 5.0;
        break;

    case 3:
        /* Visitor */
        if (distance <= 5) rate = 8.0;
        else if (distance <= 15) rate = 7.5;
        else rate = 7.0;
        break;

    default:
        printf("Invalid category");
}
```

## 2.3 Why break Is Important

The break statement is used to terminate a switch case and prevent execution from continuing into the next case.

### Example

```c
switch (category) {
    case 1:
        printf("Student");
        /* Missing break */

    case 2:
        printf("Staff");
        break;

    default:
        printf("Visitor");
}
```

If category is 1, the program prints both Student and Staff because execution continues into the next case. This is called fall-through.

A break statement exits the switch. Use break unless fall-through is intentional and documented.

## 2.4 Boundary and Invalid-Input Tests

### Distance Boundary Tests

| Input Distance (km) | Expected Result |
|---|---|
| -0.1 | Rejected: Negative distance |
| 0 | Short band; valid |
| 4.99 | Short band |
| 5 | Short band |
| 5.01 | Medium band |
| 14.99 | Medium band |
| 15 | Medium band |
| 15.01 | Long band |
| 100 | Long band; valid upper limit |
| 100.01 | Rejected: Above maximum |

### Other Input Tests

| Input | Expected Result |
|---|---|
| Category = 0 | Rejected: Invalid category |
| Category = 1, 2 or 3 | Accepted |
| Peak = -1 or 2 | Rejected: Invalid peak status |
| Concession = 2 | Rejected: Invalid concession |
| Concession = 1 for staff/visitor | Rejected: Only eligible students can claim concession |

## 2.5 Recommended Decision Structure

Use an else-if ladder for distance ranges and a switch statement for fixed passenger categories.

Validate all inputs before calculating the fare.

Check the student-concession rule separately after calculating the base fare and peak surcharge.

This approach avoids overlapping conditions and makes each business rule clear and easy to understand.

## 2.6 Nested If Versus Lookup Table

### Nested If

- Direct and easy to understand.
- Suitable for a small number of categories and distance bands.
- Uses conditional statements to select rates.

### Lookup Table

- Stores rates in an array.
- Selects a rate using category and distance-band indices.
- Makes tariff updates easier.

### Comparison

For a fixed 3 × 3 tariff, both approaches are efficient.

A lookup table uses a small fixed amount of memory and provides constant-time rate selection after determining the indices.

Nested if statements use little extra storage but can become harder to maintain when more categories and distance bands are added.

## Conclusion

Both else-if ladders and switch statements are useful for decision-making in C programming. Else-if is suitable for relational ranges, while switch is suitable for fixed values. Proper validation and the use of break statements help create reliable and error-free programs.

