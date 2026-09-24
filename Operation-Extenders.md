# Operation Extenders

Operation extenders modify the behavior of `EVAL`, `EVALR`, and `CALLP`. They are
written in parentheses after the opcode.

### (H) — Half-Adjust (Round)

Rounds the result to the target precision before assignment:

```rpgle
DCL-S a PACKED(7:1) INZ(7.0);
DCL-S b PACKED(7:0) INZ(2);
DCL-S result INT(10);

EVAL(H) result = a / b;   // 7.0 / 2 = 3.5, rounds to 4
DSPLY %CHAR(result);       // 4
```

### (R) — Round

Synonym for `(H)`:

```rpgle
EVAL(R) result = a / b;
```

### (E) — Error Capture

Prevents a runtime error from halting the program. After the operation, check
`%ERROR` to see if it failed:

```rpgle
CALLP(E) riskProc(arg);
IF %ERROR;
  DSPLY ('Call failed: ' + %CHAR(%STATUS));
ENDIF;

EVAL(E) x = someCalc();
IF %ERROR;
  DSPLY 'Calc error';
ENDIF;
```

### (M) — Move (multiple extenders)

Extenders can be combined — e.g., `EVAL(MH)` means move with half-adjust:

```rpgle
EVAL(MH) result = a / b;
```

### (P) — Pad

For string assignments, pads the target with blanks. For numeric, same as no
extender. Primarily a compatibility keyword; accepted and parsed:

```rpgle
EVAL(P) padStr = 'HELLO';
```

### (N) — No Lock

Accepted on file operations and `EVAL`; treated as a no-op outside record-level
access. Useful when porting code that uses `(N)` on READ/CHAIN:

```rpgle
EVAL(N) x = x + 1;
```

### EVALR with Extenders

`EVALR` right-adjusts the result into the target. Extenders work the same way:

```rpgle
DCL-S target CHAR(10);
DCL-S n PACKED(7:1) INZ(3.7);
EVALR(H) target = n;   // rounds to 4, right-justified in 10 chars
```
