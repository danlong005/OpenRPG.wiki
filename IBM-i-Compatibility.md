# IBM i Compatibility

Every test source is compiled by **IBM's own ILE RPG compiler** on IBM i 7.5,
and its verdict compared with OpenRPG's. This is the independent check on the
compiler: `tests/expected_output` is regenerated from OpenRPG's own output, so
the local suite can only ever confirm what OpenRPG already does.

## 77% agreement

**On 216 of 282 test sources, OpenRPG and IBM's compiler reach the same
verdict.** Agreement counts both directions: source both compilers accept, and
source both compilers reject. A shared rejection is a success — it means
OpenRPG refuses the same invalid RPG that IBM does.

| | IBM accepts | IBM rejects |
|---|---|---|
| **OpenRPG accepts** | 155 &nbsp;✅ | 60 |
| **OpenRPG rejects** | 6 | 61 &nbsp;✅ |

- **155** valid programs both compile.
- **61** invalid programs both reject — these are the negative tests,
  confirmed against a second compiler rather than trusted on their filename.
- **60** OpenRPG accepts and IBM rejects.
- **6** OpenRPG rejects and IBM accepts.

## What the disagreements are

Not every disagreement is a language difference. Of the 60 sources
OpenRPG accepts and IBM rejects:

| Cause | Files |
|---|---|
| other language difference | 24 |
| embedded SQL precompile | 18 |
| references IBM i objects | 7 |
| fixed-format or language rule | 6 |
| not a standalone program | 5 |

**30** of those come from the test environment rather than the language:
sources referencing IBM i files and data areas that exist only on a configured
system, fragments that were never standalone programs, and embedded SQL that
fails to precompile because of the verification job's locale. Setting those
aside, agreement is **86%** (216 of 252).

That leaves **36** genuine language divergences: 30 where
OpenRPG is more permissive than IBM, and 6 where it is stricter.
Both directions are tracked in `TODO.md`.


## Portability notes

If you want source that compiles under *both* OpenRPG and IBM ILE RPG, these
are the rules OpenRPG now enforces because IBM does. Each was found by putting
real source through both compilers.

### Fixed-format column rules

- **Numeric entries must be right-adjusted** in their field. `10I0` is wrong;
  `10I 0` is right — the decimal-positions entry lives in columns 41-42 and the
  digit belongs in 42. IBM reports `RNF0263` at severity 20.
- **A standalone field needs `S` in columns 24-25.** A blank definition type
  means *subfield of the enclosing data structure*; with no data structure open,
  IBM rejects it (`RNF3703`).
- **A non-blank definition type ends an open `DS` group.** An `S` field declared
  after a data structure is a new standalone, not another subfield.
- **F-specs need a File-Type (17) and File-Format (22)**, and input/update files
  need a File-Designation (18).
- **Specification order is H, F, D, I, C, O** — output specs come after the
  calculations, not before them.
- **`KEYED` is a free-form `DCL-F` keyword only.** In a fixed-format F-spec,
  keyed access is the Record-Address-Type entry: `K` in position 34.

  ```rpg
  FCUSTFILE  IF   E           K DISK
  ```

### Free-format inside fixed-format source

Code in a `/FREE` block must start at **position 8 or later**. Columns 1-5 are
the sequence-number area and 6-7 the form type and comment flag, so a two-space
indent puts your statement in the wrong columns entirely.

`**FREE` is a **file-level** declaration. A `/COPY` member is its own file: if
its content is free-format it needs its own `**FREE` line, even when the file
including it has one.

### Calculation specs

Built-in functions are **expressions**, so they are only legal in *extended*
Factor 2. This is rejected:

```rpg
C     %CHAR(count)  DSPLY
```

Assign to a field first:

```rpg
C                   EVAL      msg = %CHAR(count)
C     msg           DSPLY
```

`TAG` and `GOTO` are mirror images, which is easy to get backwards: **`GOTO`
names its target in Factor 2, `TAG` declares its label in Factor 1** with
Factor 2 blank.

```rpg
C     LOOPTOP       TAG
C                   GOTO      LOOPTOP
```

### Record-level access

On IBM i, `WRITE`, `UPDATE` and `DELETE` against an externally-described file
name the record **format**, not the file:

```rpg
C                   WRITE     CUSTFL146R
```

OpenRPG names the file. Record formats are an IBM i concept: DB2 for i tables
are native file objects carrying a format name, while the SQL databases OpenRPG
runs against — SQLite, PostgreSQL, DB2 LUW — have no such layer, so a format
name would denote nothing.

This is a deliberate boundary rather than a gap. **Display files are the
exception and do use record formats**, because a display file genuinely is a
set of named formats and `EXFMT` must name one:

```rpg
EXFMT MAINMENU;
```

So: database access names the file, display access names the format. Source
doing record-level access on externally-described database files needs the
format name replaced with the file name to move between the two.

### Free-format declarations and statements

- **Declarations come before executable code** — in the main procedure and in
  each subprocedure (`RNF0724`, `RNF0725`).
- **A `DSPLY` expression must be in parentheses**: `DSPLY ('Total: ' + x);`,
  not `DSPLY 'Total: ' + x;` (`RNF0637`).
- **`DSPLY` caps at 52 characters**, enforced at *compile* time against the
  declared length — not the value. A `CHAR(100)` field cannot be displayed even
  if it holds three characters (`RNF7016`). Assign to a `VARCHAR(52)` field
  and display that.
- **A `DCL-ENUM` constant is a name and a value**, as with `DCL-C`: `RED 1;`
  or `RED CONST(1);`. A constant with no value is rejected (`RNF3905`).
  There is no `BOOLEAN` type; use `IND`.
- **An `OVERLOAD` prototype is one statement** with no `END-PR` (`RNF3551`),
  every candidate returns its type (`RNF3244`), and a call must fit exactly
  one candidate — none is `RNF3245`, several `RNF3246`. A number passed by
  `VALUE` fits any numeric parameter, so an `INT` and a `FLOAT` candidate
  cannot be told apart.
- **Subroutines come last** in their procedure: after the first `BEGSR`, a
  statement that is not another subroutine is rejected (`RNF5005`).
- **A procedure interface is named** `*N` or the procedure's own name:
  `DCL-PI *N INT(10);`. `DCL-PI INT(10);` is rejected (`RNF3767`).
- **`ds.field` needs a `QUALIFIED` data structure** (`RNF7030`), **`PREFIX`
  is not allowed on a program-described DS** (`RNF3529`), and **`INZ` may not
  be longer than its field** (`RNF3431`).
- **`NOT` applies to indicators only** (`RNF7421`), and **`%DIV`/`%REM` by a
  literal zero** is a compile-time error (`RNF0552`).

### Other limits worth knowing

- **Object names cap at 10 characters** on IBM i, including data area names.
- **`EXTDESC('name')` is case-sensitive** and IBM i object names are uppercase,
  so a lowercase literal never resolves.

## OpenRPG extensions

Some things OpenRPG accepts are deliberate extensions that IBM will reject.
These are features, not bugs — but source using them is not portable:

- **Free-format without the `**FREE` directive.** OpenRPG detects the format
  from the source; IBM requires the directive.
- **Free-format DDS** for display files (OpenDSPF), where IBM accepts only
  column-based DDS.

<sub>Baseline generated 2026-09-24T03:55:49+00:00 against IBM i 7.5. This page is generated by `scripts/conformance-summary.py`; edit it there, not in the wiki.</sub>
