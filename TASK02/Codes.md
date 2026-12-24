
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

