# Provenance record: agentic development provenance framework

Filled using [`docs/provenance-record.md`](../provenance-record.md) per the
method in [`.agents/skills/dsg-provenance/SKILL.md`](../../.agents/skills/dsg-provenance/SKILL.md).
This record documents the implementation of the provenance framework itself,
produced continuously (in the same session that did the work), not
reconstructed afterward.

## Task summary

| Field | Value |
| --- | --- |
| Title | Add a lightweight agentic development provenance framework to the DSG template |
| Date(s) of work | 2026-12-03 |
| Documentation level | Significant (adds new repository-wide guidance, a skill, and an integration touching most top-level docs) |
| Author(s) (human) | Repository owner (git user `jli`) directing the session |
| Reviewer(s) | Unresolved — not yet reviewed |

Added provenance guidance (`docs/provenance.md`), a reusable record template
(`docs/provenance-record.md`), two fabricated illustrative examples
(`docs/provenance-examples.md`), a new agent skill
(`.agents/skills/dsg-provenance/SKILL.md`), and cross-references from
`AGENTS.md`, `README.md`, `CONTRIBUTING.md`, the PR template,
`docs/project-brief.md`, `docs/handoff.md`, `docs/README.md`, and the three
existing skills. Out of scope: CI enforcement of provenance records,
external services/databases, and new runtime dependencies (explicitly
excluded by the request).

## References

| Item | Link / identifier | Verified / reconstructed |
| --- | --- | --- |
| Commit(s) | Not yet committed as of this record; working tree on branch below contains the changes | verified (git status at time of writing) |
| Branch | `feature/agentic-provenance` | verified (`git branch --show-current`) |
| Pull request | Unresolved — not yet opened | Unavailable |
| Related issue(s) | None linked; work was scoped directly from a user request in this session | verified |
| Source files changed | `docs/provenance.md`, `docs/provenance-record.md`, `docs/provenance-examples.md`, `docs/provenance-records/2026-12-03-agentic-provenance-framework.md` (this file), `.agents/skills/dsg-provenance/SKILL.md` (new); `AGENTS.md`, `README.md`, `CONTRIBUTING.md`, `.github/pull_request_template.md`, `docs/project-brief.md`, `docs/handoff.md`, `docs/README.md`, `.agents/skills/dsg-project-kickoff/SKILL.md`, `.agents/skills/dsg-deployment/SKILL.md`, `.agents/skills/dsg-handoff/SKILL.md` (modified) | verified (`git status --short`, `git diff --stat`) |

## Agent and context

| Field | Value | Verified / reconstructed |
| --- | --- | --- |
| Agent tool / framework | Claude Code (CLI coding agent) | verified (session metadata) |
| Model / model family | Claude, Sonnet 5 family (session-reported model id `claude-sonnet-5-thinking`) | verified (session metadata); exact weights/training details are not knowable and are not claimed |
| Repository skills or instructions used | `AGENTS.md`; existing `dsg-project-kickoff`, `dsg-deployment`, `dsg-handoff` skills read for style and cross-referencing; this task used the new `dsg-provenance` skill's own method to produce this record | verified |
| Human instruction (paraphrased) | Implement a lightweight, platform-independent agentic provenance framework in this template: human-readable guidance, a reusable record template, a new agent skill supporting both continuous and retrospective provenance with explicit verified/reconstructed/unavailable labeling, integration edits across the listed files without duplicating content, two fabricated labeled examples (routine and scientific), and verification of tests/links/consistency — without adding CI enforcement, external services, or new dependencies. | verified (direct instruction in this session) |
| External context supplied | None beyond the repository itself; no external docs, issues, or prior sessions were referenced | verified |

## Implementation decisions and human interventions

- (verified) Chose to split the deliverable into guidance
  (`docs/provenance.md`), a blank template (`docs/provenance-record.md`),
  and a separate examples file (`docs/provenance-examples.md`) rather than
  one large document, matching the existing repo's pattern of small,
  single-purpose docs (`project-brief.md`, `handoff.md`, `deployment.md`
  are already separate).
- (verified) Chose `docs/provenance-records/<date>-<slug>.md` as the
  storage convention for filled records, since no existing convention
  covered per-task records and the template needed a concrete, discoverable
  location rather than leaving it unspecified.
- (verified) Required every captured fact to be labeled verified /
  reconstructed / unavailable in both the template and the skill, per the
  explicit requirement to distinguish evidence from reconstruction and
  surface unavailable information rather than omit or guess it.
- (verified) Kept all integration edits to one or two sentences per file
  and linked to `docs/provenance.md` instead of restating its content, to
  satisfy the "avoid duplicating information already recorded elsewhere"
  requirement and match the existing terse cross-referencing style (e.g.
  how `docs/handoff.md` already links to `docs/deployment.md`).
- (verified) Added a "Provenance" section to `.github/pull_request_template.md`
  rather than folding it into "Delivery impact", so it stays visible without
  overloading the existing section's meaning; allowed "Not applicable" for
  routine changes consistent with the template's existing tone.
- (verified) Did not add any CI step, external service, database, or new
  Python dependency, and did not make provenance records mandatory in CI,
  per explicit instruction; this was a deliberate scope boundary, not an
  oversight.
- No human correction or override occurred during this session; the
  approved plan was implemented as written. If a reviewer requests changes,
  they should be appended here rather than silently rewriting this section.

## Verification and validation

| Check | Command / method | Result | Verified / reconstructed |
| --- | --- | --- | --- |
| Unit tests | `python3.12 -m venv <tmp>; <tmp>/bin/python -m pip install -e .; python -m unittest discover -s tests -v` | 7 tests passed, 0 failures | verified (ran in this session) |
| Documented test command (`uv run --locked python -m unittest discover -s tests -v`) | Attempted first | `uv: command not found` — `uv` is not installed in this execution environment | verified; this is a verification limitation, not a project defect — see Known limitations |
| Relative Markdown link check | Extracted every `](...)`-style relative link from all new/changed Markdown files and resolved each against the filesystem with a small Python check | All resolved links point to existing files; no broken links found | verified |
| Vendor/model lock-in check | `grep -niE "openai|anthropic|gpt-|require(s)? claude|must use claude|only works with"` across new provenance files | No matches — guidance does not require a specific model or vendor | verified |
| Secret/credential pattern check | `grep -niE "api[_-]?key|secret|password|token=|BEGIN (RSA|PRIVATE)"` across new provenance files | Matches were only the guidance text instructing authors to keep secrets out; no actual secret values present | verified |
| Consistency re-read | Re-read `AGENTS.md`, `README.md`, `docs/README.md`, and all four skill files after editing | Terminology consistent (`docs/provenance.md` as the guidance anchor, `docs/provenance-records/` as the storage location); no restated substance found outside `docs/provenance.md` and the skill | verified |
| Container build / CI run | Not performed | Not run in this session; no source/runtime files changed, so container and CI behavior is not expected to change, but this was not executed | Unavailable |

## Runtime environment

Verified: Python 3.12 (`python3.12`) via a temporary virtual environment,
package installed with `pip install -e .` from the working tree (no pinned
`uv.lock` resolution was exercised, since `uv` was unavailable in this
execution environment). Reconstructed/assumed: CI (`astral-sh/setup-uv`,
Python 3.11/3.12/3.13 matrix per `.github/workflows/ci.yml`) was not run in
this session and should be checked on push.

## Human review

| Field | Value |
| --- | --- |
| Review result | Unresolved — pending human review of the diff |
| Scope of review | Unresolved |
| Outstanding concerns | None raised yet; none committed or pushed as of this record |

## Known limitations and follow-ups

- `uv` is not installed in this execution environment; the documented
  `uv run --locked ...` command could not be run as written. Tests were
  verified with a plain `python3.12` virtual environment instead. Re-run
  the documented `uv` commands once `uv` is available, and treat that as
  the authoritative check before merging.
- No commit, push, or pull request has been created for this work; this
  record's "References" section will need its commit hash filled in once
  committed.
- Container build and CI were not exercised in this session.
- No human review has occurred yet.
