# Program-Described Files (I-Specs and O-Specs)

Everything in the [Record-Level Access](Record-Level-Access) chapter runs
against a database table over ODBC. Program-described files are the other kind:
**flat files with a byte-position field layout**, described by I-specs and
O-specs rather than by an external descriptor. They are available from
fixed-format source only.

### The On-Disk Format

Real IBM i program-described files are pure fixed-width bytes on a
record-oriented file system, which has no equivalent on macOS, Linux or
Windows. OpenRPG uses a portable convention instead: **one record per line** —
exactly the declared record length in bytes, right-padded with spaces or
truncated to fit, followed by a newline. Fixed width makes byte-offset seeking
for `UPDATE` trivial.

Numeric fields are stored as plain ASCII digits, right-justified and
zero-padded, with an implied decimal point and an optional leading `-`. This is
an OpenRPG interchange format, not literal IBM i on-disk semantics.

### A Complete Example

```rpgle
     HDFTACTGRP(*NO)
     FTESTFL          25           DISK
     ITESTFL
     I                             A1    20     NAME
     I                             S21   25   0 AGE
     OTESTFL
     O                       NAME             20
     O                       AGE              25
      /free
  NAME = 'Alice';
  AGE = 30;
  WRITE TESTFL;
      /end-free
     C                   READ      TESTFL
     C                   DOW       NOT %EOF(TESTFL)
     C     %TRIM(NAME)   DSPLY
     C                   READ      TESTFL
     C                   ENDDO
     C                   RETURN
```

The F-spec gives the record length in positions 23-27 and leaves the file
format column blank (program-described). Field names from the I-spec become
ordinary program variables.

### I-Spec — Input Layout

An I-spec file has one **record identification** line per record type,
optionally followed by **field description** lines.

Record identification:

| Positions | Field |
|-----------|-------|
| 7-16 | File name |
| 21-22 | Record identifying indicator |
| 23-30, 31-38, 39-46 | Up to three identification code sets |

Each code set is a position, an optional `N`, a code part and a character —
which together say "the byte at this position is (or is not) this character".
Only code part `C` (character) is supported; the EBCDIC-era zone (`Z`) and digit
(`D`) tests are rejected.

Field description:

| Positions | Field |
|-----------|-------|
| 36 | Data format |
| 37-41 | From byte position |
| 42-46 | To byte position |
| 47-48 | Decimal positions |
| 49-62 | Field name |
| 63-64 | Control level (`L1`-`L9`) |
| 69-70 | Plus indicator |
| 71-72 | Minus indicator |
| 73-74 | Zero-or-blank indicator |

Date, time, timestamp, graphic and indicator formats (`D`/`T`/`Z`/`G`/`N`) are
rejected at parse time — a `CHAR` field still works fine for date text if you
do not need real date parsing.

Control levels in positions 63-64 parse and are accepted, but do not yet set
anything at run time.

### O-Spec — Output Layout

One record identification line per file, followed by one field or constant line
each:

| Positions | Field |
|-----------|-------|
| 30-43 | Field name — blank if a constant is given instead |
| 44 | Edit code |
| 45 | Blank-after (`B`) |
| 47-51 | End position |
| 53-80 | Constant or edit word |

Field width is inferred from the gap to the previous field's end position, not
from the field's own declared length. End positions must be absolute — the
relative `+n`/`-n` forms are not supported. Edit codes use the same engine as
`%EDITC`.

**A file may have exactly one O-spec record format.** A second one is rejected
with a clear error rather than silently overwriting the first, because
disambiguating them needs the record-type and `EXCEPT` mechanisms, which are
not implemented.

### Supported Operations

| Opcode | Behavior |
|--------|----------|
| `READ` | Sequential read, dispatching on record type |
| `WRITE` | Append a record |
| `UPDATE` | Rewrite the record just read, in place |

`CHAIN`, `SETLL`, `SETGT` and `DELETE` are **not** supported on
program-described files — keyed access needs F-spec key-field columns that are
not modeled for them. `EXCEPT`, O-spec spacing and skipping, and printer paging
are also unavailable; there is no PRINTER runtime in this compiler for any file
type.

A program just writes `READ MYFILE;` regardless of which kind of file `MYFILE`
is — the compiler picks the flat-file or the RLA path from the declaration.
