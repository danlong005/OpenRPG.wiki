# Varying-Dimension Arrays

### DIM(\*VAR) — Fixed Capacity, Variable Size

Declare an array with a maximum capacity but let the active size grow at runtime:

```rpgle
DCL-S scores INT(10) DIM(*VAR: 100);   // up to 100 elements

// Set the active size
%ELEM(scores) = 5;
scores(1) = 90;
scores(2) = 85;
// ...

DSPLY ('Count: ' + %CHAR(%ELEM(scores)));   // 5
```

### DIM(\*AUTO) — Grows Automatically

`DIM(*AUTO: max)` behaves like `DIM(*VAR: max)` but the array expands as you assign to
higher indices — no explicit `%ELEM(arr) = n` required:

```rpgle
DCL-S tags VARCHAR(20) DIM(*AUTO: 50);

tags(1) = 'alpha';
tags(2) = 'beta';
tags(3) = 'gamma';
// %ELEM(tags) is now 3 automatically
DSPLY %CHAR(%ELEM(tags));    // 3
```

### %ELEM(\*ALLOC) and %ELEM(\*KEEP)

Control the underlying buffer capacity separately from the active element count:

```rpgle
DCL-S nums INT(10) DIM(*VAR: 10);

// Expand allocation beyond the declared max
%ELEM(nums : *ALLOC) = 50;
DSPLY %CHAR(%ELEM(nums : *ALLOC));   // 50 — capacity
DSPLY %CHAR(%ELEM(nums));            // 0  — active size unchanged

// Populate 5 elements
%ELEM(nums) = 5;
FOR i = 1 TO 5;
  nums(i) = i * 10;
ENDFOR;

// Shrink active count without releasing the buffer
%ELEM(nums : *KEEP) = 3;
DSPLY %CHAR(%ELEM(nums));            // 3  — active size
DSPLY %CHAR(%ELEM(nums : *ALLOC));   // 50 — capacity still intact
```

Use `*KEEP` when you want to reuse the same buffer across iterations without
repeated reallocations.

### Arrays of Data Structures

```rpgle
DCL-DS employee QUALIFIED DIM(*VAR: 50);
  id   INT(10);
  name VARCHAR(40);
END-DS;

%ELEM(employee) = 2;
employee(1).id = 101;
employee(1).name = 'Alice';
employee(2).id = 102;
employee(2).name = 'Bob';

DSPLY employee(1).name;
```
