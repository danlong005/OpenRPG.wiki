# IBM i Compatibility

OpenRPG is a clean-room RPG IV compiler: it was written from IBM's published
language reference, not from IBM's source. That raises an obvious question —
**is the RPG it accepts actually RPG?**

To answer it, the entire test corpus is compiled on a real IBM i (7.5) by
**IBM's own ILE RPG compiler**, and its verdict is compared with OpenRPG's.
This is the only check that can find source OpenRPG accepts but real RPG
rejects, because `tests/expected_output` is regenerated from OpenRPG's own
output — the local suite can only ever confirm what OpenRPG already does.

## Current results

| | |
|---|---|
| Test sources compiled by IBM | **221** |
| Accepted by IBM's compiler | **100** |
| Rejected | 121 |

**A rejection is not automatically a defect.** 43 of the 121
rejections are *negative tests* — sources that exist to be rejected, where IBM
agreeing with OpenRPG that they are invalid is the passing result. Others
reference IBM i objects (files, data areas) that only exist on a configured
system, or are fragments that were never standalone programs.

Comparing both compilers' verdicts directly, **129 of 221 agree**.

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

### Other limits worth knowing

- **`DSPLY` caps at 52 characters**, enforced at *compile* time against the
  declared length — not the value. A `CHAR(100)` field cannot be displayed even
  if it holds three characters.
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

## Running the check yourself

The verdicts are recorded in `ibmi-conformance-baseline.json`, keyed by the
SHA-256 of each source, so a report needs no network:

```bash
scripts/conformance-summary.py --out compatibility.md
```

Verifying against the machine needs an IBM i account and SSH access:

```bash
PUB400_USER=youruser scripts/ibmi-conformance.sh --changed-only
```

CI checks on every push that no test source has drifted from its verified
verdict, and re-verifies changed sources weekly.

<sub>Baseline generated 2026-08-30T21:52:48+00:00 against IBM i 7.5.</sub>
