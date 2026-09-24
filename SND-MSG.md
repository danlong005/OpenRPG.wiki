# SND-MSG

`SND-MSG` sends a message to the program message queue. In OpenRPG, `*INFO` and
`*DIAG` messages are written to stderr. `*ESCAPE` raises a catchable exception.

### Syntax

```rpgle
SND-MSG *INFO 'Informational message';
SND-MSG *DIAG 'Diagnostic detail';
SND-MSG *ESCAPE 'Fatal error text';

// TYPE() keyword form
SND-MSG TYPE(*INFO) 'Processing complete';

// Bare form — defaults to *INFO
SND-MSG 'Something happened';

// Variable message
DCL-S msg VARCHAR(100);
msg = 'Row count: ' + %CHAR(rowCount);
SND-MSG *DIAG msg;
```

### Catching \*ESCAPE with MONITOR

`*ESCAPE` is the only message type that can interrupt normal flow. Wrap it in a
`MONITOR` block to handle it gracefully:

```rpgle
MONITOR;
  SND-MSG *ESCAPE 'Validation failed';
ON-ERROR;
  DSPLY ('Caught: ' + %CHAR(%STATUS));
ENDMON;
```
