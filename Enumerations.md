# Enumerations

`DCL-ENUM` defines a named set of constants. Use `QUALIFIED` so each value is
accessed with the enum name as a prefix.

```rpgle
DCL-ENUM Color QUALIFIED;
  Red;       // 0
  Green;     // 1
  Blue;      // 2
END-ENUM;

DCL-S paint INT(10);
paint = Color.Green;

SELECT;
  WHEN paint = Color.Red;
    DSPLY 'Red';
  WHEN paint = Color.Green;
    DSPLY 'Green';
  WHEN paint = Color.Blue;
    DSPLY 'Blue';
ENDSL;
```

### BOOLEAN Type

`BOOLEAN` is a built-in type that holds `*ON` or `*OFF`:

```rpgle
DCL-S isReady BOOLEAN INZ(*OFF);
DCL-S hasError BOOLEAN;

isReady = *ON;

IF isReady AND NOT hasError;
  DSPLY 'Ready and no errors';
ENDIF;
```
