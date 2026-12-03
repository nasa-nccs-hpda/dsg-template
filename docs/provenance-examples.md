# Provenance record examples

Two illustrative, fabricated examples of [the provenance record
template](provenance-record.md), referenced from [`docs/provenance.md`](provenance.md).
**Neither example describes real work in this repository.** No experimental
results, model behavior, or test output below is an actual measurement;
they are placeholders showing the expected shape and level of detail.

---

## Example A — ILLUSTRATIVE EXAMPLE, FABRICATED FOR DEMONSTRATION

### Routine-adjacent example promoted to "Significant" because it changes CLI behavior

### Task summary

| Field | Value |
| --- | --- |
| Title | Reject CSV files with duplicate column names in `dsg-project` CLI |
| Date(s) of work | 2026-01-14 |
| Documentation level | Significant |
| Author(s) (human) | Example maintainer |
| Reviewer(s) | Example reviewer |

The CLI previously accepted CSV files with duplicate header names and
silently kept the last column's values. This is a behavior change (new
failure mode), not a pure bug fix, so it gets a record rather than just a
commit message.

### References

| Item | Link / identifier |
| --- | --- |
| Commit(s) | `abc1234` (example, not a real commit) |
| Branch | `fix/duplicate-columns` |
| Pull request | `#42` (example) |
| Related issue(s) | `#39` (example) |
| Source files changed | `src/dsg_project/cli.py`, `tests/test_cli.py` |

### Agent and context

| Field | Value |
| --- | --- |
| Agent tool / framework | Example: a CLI coding agent |
| Model / model family | Example: a general-purpose coding model |
| Repository skills or instructions used | `AGENTS.md` (implementation and verification section) |
| Human instruction (paraphrased) | "CSVs with repeated column names should fail with a clear error instead of silently dropping data." |
| External context supplied | Linked issue `#39` describing the silent data loss |

### Implementation decisions and human interventions

- (reconstructed) Chose to validate uniqueness immediately after reading the
  header, before counting rows, so the error surfaces before any partial
  work — consistent with the existing "fail fast on malformed input" pattern
  already used for empty header cells.
- (reconstructed) Considered normalizing column names (case-insensitive)
  before comparing, but rejected it: the brief for this example gave no
  requirement for case-insensitive matching, and inventing one would widen
  scope beyond the reported issue.
- (reconstructed) Human reviewer requested the error message include the
  duplicate name; initial agent output only said "duplicate column names."

### Verification and validation

| Check | Command / method | Result | Verified / reconstructed |
| --- | --- | --- | --- |
| Unit tests | `uv run --locked python -m unittest discover -s tests -v` | Example: all tests passed, including new case for duplicate headers | reconstructed |
| Manual CLI check | `uv run --locked dsg-project examples/duplicate.csv` | Example: exits 1 with the new error message | reconstructed |

Nothing is marked `(verified)` in this example because it is fabricated and
no command was actually run for it.

### Runtime environment

Example: Python 3.12 via `uv`, dependencies per the committed `uv.lock` at
the referenced commit.

### Human review

| Field | Value |
| --- | --- |
| Review result | Example: approved after requested message wording change |
| Scope of review | Full diff |
| Outstanding concerns | None recorded in this example |

### Known limitations and follow-ups

None recorded in this example.

---

## Example B — ILLUSTRATIVE EXAMPLE, FABRICATED FOR DEMONSTRATION

### AI-assisted scientific legacy code modernization

### Task summary

| Field | Value |
| --- | --- |
| Title | Port a legacy Fortran-derived trapezoidal-integration routine to Python |
| Date(s) of work | 2026-02-03 to 2026-02-05 |
| Documentation level | Scientific / reproducibility-sensitive |
| Author(s) (human) | Example research software engineer |
| Reviewer(s) | Example domain scientist |

Example scenario: a 20-year-old Fortran routine computing a numerical
integral is reimplemented in Python so it can be maintained by the current
team. Scientific legacy ports carry extra risk: a faithful-looking rewrite
can silently change numerical results.

### References

| Item | Link / identifier |
| --- | --- |
| Commit(s) | `def5678` (example, not a real commit) |
| Branch | `port/legacy-integration` |
| Pull request | `#101` (example) |
| Related issue(s) | `#95` (example) |
| Source files changed | `src/legacy_port/integration.py` (example path), original `integrate.f` kept under `legacy/` for reference |

### Agent and context

| Field | Value |
| --- | --- |
| Agent tool / framework | Example: an IDE-integrated coding agent |
| Model / model family | Example: a general-purpose coding model with a separate numerical-review pass |
| Repository skills or instructions used | Example project's equivalent of `docs/provenance.md` scientific-level guidance |
| Human instruction (paraphrased) | "Reimplement this routine in Python, preserving numerical behavior; flag anything you can't confirm matches the original." |
| External context supplied | Original Fortran source and a published paper describing the method (cited, not reproduced here) |

### Implementation decisions and human interventions

- (reconstructed) Preserved the original algorithm's loop structure and
  summation order rather than vectorizing it, because floating-point
  summation order can change results at the precision the domain scientist
  cares about; vectorization was deferred to a follow-up once numerical
  equivalence is independently confirmed.
- (reconstructed) Agent flagged that the original Fortran used single
  precision (`REAL`) while the naive Python port defaults to double
  precision; human decided to keep double precision going forward and
  documented the expected small numerical divergence rather than forcing
  single precision for a superficial match.
- (reconstructed) Human intervened to add a regression comparison against
  stored legacy outputs for a fixed set of inputs, because the agent's
  initial test only checked that the function ran without error, not that
  its output matched the legacy routine.

### Verification and validation

| Check | Command / method | Result | Verified / reconstructed |
| --- | --- | --- | --- |
| Regression vs. legacy outputs | Example: compare Python output to stored Fortran output for N reference inputs at a stated tolerance | Example: described as matching within the stated tolerance for the reference inputs checked | reconstructed |
| Unit tests | Example project's test command | Example: passed | reconstructed |
| Independent reproduction | Not performed in this example | Explicitly unavailable — no second implementation or external reviewer re-ran the comparison | Unavailable |

This example intentionally shows an `Unavailable` row: a real scientific
port should say so plainly when independent reproduction has not happened,
rather than implying more confidence than the work supports.

### Runtime environment

Example: pinned Python version and dependency lock for the port, plus the
original Fortran compiler/version used to produce the legacy reference
outputs it was checked against (needed for anyone trying to regenerate the
comparison).

### Human review

| Field | Value |
| --- | --- |
| Review result | Example: conditionally approved; domain scientist signed off on the numerical comparison but asked for the precision discussion to be recorded (see decisions above) |
| Scope of review | Full diff plus the regression comparison data |
| Outstanding concerns | Example: vectorized version deferred; single-vs-double precision divergence not yet characterized beyond the tested reference inputs |

### Known limitations and follow-ups

Example: comparison only covers the reference inputs used during this task;
broader input coverage and an independent re-implementation check are
recorded as open follow-ups, not treated as done.
