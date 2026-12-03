# Provenance record template

Copy this file to `docs/provenance-records/<YYYY-MM-DD>-<short-slug>.md` and
fill it in for a significant or scientific/reproducibility-sensitive
AI-assisted change (see [`docs/provenance.md`](provenance.md) for which
level applies). Use `Unresolved` for a decision still pending and
`Not applicable` with a reason for a field that does not apply. For each
filled field, mark it `(verified)` when backed by direct evidence (a
command you ran, a commit hash, a file) or `(reconstructed)` when inferred
or summarized after the fact from indirect evidence (commit messages, PR
text, memory of the session). Use `Unavailable` rather than guessing when
neither applies.

## Task summary

| Field | Value |
| --- | --- |
| Title | Unresolved |
| Date(s) of work | Unresolved |
| Documentation level | Unresolved (Routine / Significant / Scientific) |
| Author(s) (human) | Unresolved |
| Reviewer(s) | Unresolved |

Describe the task and its scope in 2-4 sentences: the problem, the intended
outcome, and anything explicitly out of scope.

## References

| Item | Link / identifier |
| --- | --- |
| Original/upstream repository | Unresolved |
| Branch | Unresolved |
| Original version or commit(s) | Unresolved |
| Starting commit | Unresolved |
| Output commit(s) or PR | Unresolved |
| Original modules or algorithms | Not applicable / reference |
| Generated or translated modules | Not applicable / reference |
| Related issue(s) | Unresolved |
| Source files changed | Unresolved |
| External code and licensing | Unresolved |

## Agent and context

| Field | Value |
| --- | --- |
| Agent tool / framework | Unresolved |
| Agent tool version | Unresolved |
| Model / model family | Unresolved |
| Model provider or endpoint | Unresolved |
| Relevant model settings | Unresolved |
| Tools and skills used | Unresolved |
| Repository skills or instructions used | Unresolved |
| Human instruction (paraphrased) | Unresolved |
| External context supplied (docs, issues, prior art) | Unresolved |

Do not paste raw conversation transcripts or API logs here; summarize.

## Implementation decisions and human interventions

List the decisions a reviewer could not reconstruct from the diff alone:
chosen approach and why, rejected alternatives, and any point where a human
corrected, rejected, or overrode agent output. Mark each as `(verified)` or
`(reconstructed)`.

## Verification and validation

| Check | Command / method | Result | Verified / reconstructed |
| --- | --- | --- | --- |
| Unresolved | Unresolved | Unresolved | Unresolved |

State what could not be checked and why. Support reported results with
direct evidence and distinguish current verification from historical
verification. Mark checks that were not performed explicitly.

## Runtime environment

Record what is needed to repeat the verification above: runtime/language
version, dependency lock file commit, OS/container image, and any other
environment detail. `Unresolved` if not captured.

## Human review

| Field | Value |
| --- | --- |
| Review result | Unresolved |
| Scope of review (full diff / targeted / none yet) | Unresolved |
| Outstanding concerns | Unresolved |

## Scientific and Numerical Validation

Complete this section when the change affects scientific results, numerical algorithms, or reproducibility.
- Reference implementation and version:

- Scientific assumptions and algorithm changes:

- Input datasets, versions, and checksums:

- Experiment configuration:

- Numerical precision and acceptance tolerances:

- Validation metrics:

- Reference and generated results:

- Hardware, compiler, and runtime configuration:

- Performance and scaling measurements, if applicable:

- Location of validation scripts and supporting artifacts:

- Independent reproduction status:

- Known scientific or numerical limitations:

## Supporting evidence and retention

For significant evidence stored outside the repository, record its durable
location and the information needed by a future maintainer to retrieve it.

| Evidence   | Location / version / identifier | Owner / access requirements |
| ---------- | ------------------------------- | --------------------------- |
| Unresolved | Unresolved                      | Unresolved                  |

Identify any evidence stored in temporary or expiring locations and note
whether it needs to be archived.

Mark this section as `Not applicable` if all essential evidence is already
retained in the repository.

## Known limitations and follow-ups

List anything left incomplete, unverified, or deferred, with an owner where
known. Carry operational follow-ups into [`docs/handoff.md`](handoff.md) if
they affect delivery.
