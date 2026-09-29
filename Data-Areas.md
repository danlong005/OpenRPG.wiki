# Data Areas

Data areas are persistent named storage outside of any single program. On IBM i
they are system objects; in OpenRPG they are plain files on the local filesystem,
stored in `$TMPDIR` (typically `/tmp`).

### Declare a Data Area Variable

Add `DTAARA` to a `DCL-S`. The data area's name is quoted, as on IBM i:

```rpgle
// *LDA — the Local Data Area (one per job/process)
DCL-S LdaData CHAR(256) DTAARA(*LDA);

// Named data area: a name of at most 10 characters (IBM: RNF0653)
DCL-S Config CHAR(100) DTAARA('APPCONFIG');

// Unquoted, DTAARA names a variable that holds the data area's name,
// which may include a library: 'MYLIB/APPCONFIG'
DCL-S daName CHAR(21) INZ('APPCONFIG');
DCL-S Config2 CHAR(100) DTAARA(daName);

// DTAARA alone uses the field's own name: data area SETTINGS
DCL-S Settings CHAR(100) DTAARA;
```

`DTAARA` on a data structure (`DCL-DS ... DTAARA`) is not supported yet.

### IN — Read from Data Area

```rpgle
IN LdaData;
DSPLY %TRIM(LdaData);
```

`IN *LOCK name` reads and locks, as on IBM i. `IN *DTAARA` reads every data
area the program defines.

### OUT — Write to Data Area

```rpgle
LdaData = 'SESSION_ID=ABC123';
OUT LdaData;
```

### UNLOCK — Release the Lock

`IN *LOCK` acquires an exclusive lock on a named data area. `UNLOCK` releases
it when you are done so other programs can access it; `UNLOCK *DTAARA`
releases every one. The local, group and program-initialization data areas
(`*LDA`, `*GDA`, `*PDA`) are never locked, and IBM i rejects `UNLOCK` of them
(RNF7091). In OpenRPG, data areas are files and are never locked, so `*LOCK`
and `UNLOCK` are accepted and have no effect.

```rpgle
IN *LOCK Config;
// ... use Config ...
UNLOCK Config;
```

### Round-Trip Example

```rpgle
DCL-S LdaData CHAR(20) DTAARA(*LDA);

LdaData = 'HELLO DATA AREA     ';
OUT LdaData;

LdaData = '';      // clear local copy
IN LdaData;        // read back from storage

DSPLY %TRIM(LdaData);   // HELLO DATA AREA
```

### Named Data Areas

```rpgle
DCL-S MyConfig CHAR(50) DTAARA('RPGCONFIG');

MyConfig = 'VERSION=2.0';
OUT MyConfig;

MyConfig = '';
IN *LOCK MyConfig;
DSPLY %SUBST(MyConfig: 1: 11);   // VERSION=2.0
UNLOCK MyConfig;
```

> Data area files are created automatically on `OUT` if they do not exist.
> On IBM i the equivalent would be `CRTDTAARA`.
