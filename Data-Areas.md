# Data Areas

Data areas are persistent named storage outside of any single program. On IBM i
they are system objects; in OpenRPG they are plain files on the local filesystem,
stored in `$TMPDIR` (typically `/tmp`).

### Declare a Data Area Variable

Add `DTAARA` to a `DCL-S` or `DCL-DS`:

```rpgle
// *LDA — the Local Data Area (one per job/process)
DCL-S LdaData CHAR(256) DTAARA(*LDA);

// Named data area
DCL-S Config CHAR(100) DTAARA(APPCONFIG);
```

### IN — Read from Data Area

```rpgle
IN LdaData;
DSPLY %TRIM(LdaData);
```

### OUT — Write to Data Area

```rpgle
LdaData = 'SESSION_ID=ABC123';
OUT LdaData;
```

### UNLOCK — Release the Lock

`IN` acquires an exclusive lock on the data area. `UNLOCK` releases it when you
are done reading so other programs can access it:

```rpgle
IN LdaData;
// ... use LdaData ...
UNLOCK LdaData;
```

### Round-Trip Example

```rpgle
DCL-S LdaData CHAR(20) DTAARA(*LDA);

LdaData = 'HELLO DATA AREA     ';
OUT LdaData;

LdaData = '';      // clear local copy
IN LdaData;        // read back from storage

DSPLY %TRIM(LdaData);   // HELLO DATA AREA
UNLOCK LdaData;
```

### Named Data Areas

```rpgle
DCL-S MyConfig CHAR(50) DTAARA(RPGCONFIG);

MyConfig = 'VERSION=2.0';
OUT MyConfig;

MyConfig = '';
IN MyConfig;
DSPLY %SUBST(MyConfig: 1: 11);   // VERSION=2.0
UNLOCK MyConfig;
```

> Data area files are created automatically on `OUT` if they do not exist.
> On IBM i the equivalent would be `CRTDTAARA`.
