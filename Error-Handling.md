# Error Handling

### MONITOR / ON-ERROR

```rpgle
MONITOR;
  result = numerator / denominator;
ON-ERROR;
  DSPLY 'Division error!';
  result = 0;
ENDMON;
```

### *PSSR (Program Status Subroutine)

```rpgle
BEGSR *PSSR;
  DSPLY ('Unhandled error: ' + %CHAR(%STATUS));
ENDSR;
```

### ON-EXIT

```rpgle
DCL-PROC ProcessData;
  DCL-PI *N;
  END-PI;
  DCL-S abnormal IND;

  // ... processing ...

  ON-EXIT abnormal;
    IF abnormal;
      DSPLY 'Procedure ended abnormally';
    ENDIF;
    // cleanup code always runs
END-PROC;
```
