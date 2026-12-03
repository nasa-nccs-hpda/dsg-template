# Agentic development provenance

Guidance for recording how AI coding agents contributed to this project, so
an independent developer can later understand, verify, reproduce, maintain,
and extend the result without access to the original developer or AI
session. This is rule-of-thumb guidance, not a compliance process; it does
not depend on a particular AI model, agent framework, or vendor.

## Purpose and scope

AI-generated and AI-assisted changes carry the same review and maintenance
obligations as any other change, plus one extra risk: the reasoning behind a
change can be easy to lose once the agent session ends. Provenance here means
keeping enough of that reasoning and evidence that someone with no access to
the original session can still answer: what changed, why, which tool
produced it, what was checked, and what remains unverified.

This applies to any agent (Claude Code, another CLI agent, an IDE assistant,
a hosted agent platform) and any model. Guidance is written to be read by
the next developer, not by a specific tool.

## Minimum information to retain

For any AI-assisted change worth tracking (see "Documentation levels"
below), retain at minimum:

- The commit(s), branch, pull request, and/or issue the change belongs to.
- A description of what changed and why, in the commit message and/or PR
  description — this is normally sufficient for routine changes and does not
  need a separate record.
- For significant or scientific work (defined below), a filled copy of
  [the provenance record template](provenance-record.md) under
  `docs/provenance-records/`.

Do not retain full agent chat transcripts, raw tool-call logs, or API
request/response bodies in the repository; they are large, may contain
sensitive context, and are not a substitute for a reviewable summary.

## Source-code lineage

Prefer evidence that already exists over new paperwork:

- Git history (commits, authorship, branch) is the primary lineage record.
  Write commit messages that state what changed and why, not just what.
- Link a provenance record to the commit(s)/PR it documents rather than
  re-describing the diff.
- If an agent generated code from a template, example, or another project,
  note the source and license implications in the change itself (e.g. a
  comment or the PR description), not only in a provenance record.

## AI models, agent frameworks, prompts, skills, and context

Record, to the extent known:

- The agent tool/framework (e.g., "Claude Code", "an IDE agent"), and the
  model or model family used, if available. If the exact model/version is
  not knowable after the fact, say so explicitly rather than guessing.
- Which repository skill(s) or instruction files guided the work (e.g. this
  repository's `AGENTS.md` and `.agents/skills/*/SKILL.md` files).
- The substance of the human instruction that drove the change (a short
  paraphrase is enough; do not paste large amounts of raw conversation into
  the repository).
- Any external context the agent was given (linked issue, design doc,
  prior incident) — link to it rather than copying it.

## Implementation decisions and human interventions

Record the decisions a reviewer could not reconstruct from the diff alone:
why one approach was chosen over another, constraints that ruled out
alternatives, and any point where a human corrected, rejected, or
overrode the agent's output. This is usually the most valuable part of a
provenance record because it is the part that disappears fastest once the
session ends.

## Verification, validation, and reproducibility

State what was actually run and what its result was — do not describe a
check as passing without having run it in this session. For each
significant change, record:

- Exact commands run (tests, linting, builds) and their outcome.
- What could not be checked (e.g., no access to a staging environment) and
  why, so the gap is visible instead of silently assumed.
- Enough environment detail (runtime version, dependency lock file commit,
  OS/container) that another developer could attempt the same check.

Passing tests or a successful build are evidence for the specific thing they
test; they are not evidence of client acceptance, production readiness, or
scientific correctness. Keep those claims separate, following the same
distinction already used in [`docs/handoff.md`](handoff.md) and
[`docs/deployment.md`](deployment.md).

## Documentation levels

Match effort to risk and reuse value; do not create a record for every
commit.

| Level | Examples | Expectation |
| --- | --- | --- |
| Routine | Typo fixes, dependency bumps, small bug fixes, adding a test | Clear commit message and PR description are sufficient. No separate provenance record. |
| Significant | New features, API/behavior changes, refactors touching multiple files, anything a receiving maintainer would need to understand months later | Fill [the provenance record template](provenance-record.md); link it from the PR. |
| Scientific / reproducibility-sensitive | Modernizing or reimplementing legacy analytical/scientific code, numerical algorithm changes, anything where correctness depends on matching prior behavior or published results | Fill the template in full, including environment and verification detail sufficient for independent reproduction; explicitly flag any result that is unverified, approximate, or could not be compared against a reference implementation. |

See [`docs/provenance-examples.md`](provenance-examples.md) for one
illustrative example at the routine level and one at the scientific level.
Both are fabricated for demonstration and are clearly labeled as such.

## Security, confidentiality, and retention

- Never record credentials, access tokens, real customer data, or other
  secrets in a provenance record, prompt summary, or linked issue. This
  follows the same rule already stated in [`AGENTS.md`](../AGENTS.md) and
  [`CONTRIBUTING.md`](../CONTRIBUTING.md).
- Treat full agent session transcripts as potentially sensitive (they may
  include pasted internal content); if a platform retains them, note where
  access-controlled transcripts live rather than copying their contents here.
- Provenance records live in the repository and are visible to anyone with
  repository access; write them accordingly. Link to an access-controlled
  system for anything more sensitive, the same way [`docs/handoff.md`](handoff.md)
  handles secret locations.
- Retain provenance records for at least as long as the code they describe
  is in use; they are part of the maintainability of the deliverable, not a
  temporary development artifact.

## Where records live

- Guidance: this file.
- Reusable blank template: [`docs/provenance-record.md`](provenance-record.md).
- Filled records for significant/scientific tasks:
  `docs/provenance-records/<YYYY-MM-DD>-<short-slug>.md`.
- Fabricated worked examples: [`docs/provenance-examples.md`](provenance-examples.md).
- Workflow for collecting or reconstructing a record:
  [`.agents/skills/dsg-provenance/SKILL.md`](../.agents/skills/dsg-provenance/SKILL.md).
