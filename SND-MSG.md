# SND-MSG

`SND-MSG` sends a message to the program message queue. The message type is one
of `*INFO` (the default), `*DIAG`, `*COMP`, `*STATUS`, `*NOTIFY` or `*ESCAPE`. In
OpenRPG every message is written to stderr, prefixed with its type, and
`*ESCAPE` also raises a catchable exception.

### Syntax

```rpgle
SND-MSG *INFO 'Informational message';
SND-MSG *DIAG 'Diagnostic detail';
SND-MSG *ESCAPE 'Fatal error text';

SND-MSG *COMP 'Processing complete';

// %TARGET names the receiving call-stack entry. It is accepted and has no
// effect here, since every message goes to stderr.
SND-MSG *INFO 'Sent to the caller' %TARGET(*CALLER);

// Bare form — defaults to *INFO
SND-MSG 'Something happened';

// Variable message
DCL-S msg VARCHAR(100);
msg = 'Row count: ' + %CHAR(rowCount);
SND-MSG *DIAG msg;
```

The type is written directly after `SND-MSG`. `SND-MSG TYPE(*INFO) 'text'` is
rejected: IBM i reads `TYPE` as a variable name (RNF0203).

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
