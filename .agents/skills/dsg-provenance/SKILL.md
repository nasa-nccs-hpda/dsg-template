---
name: dsg-provenance
description: Capture or reconstruct provenance for AI-assisted development work — agent/model, prompts/skills, decisions, and verification — so the change is understandable and reproducible without the original session. Use while doing significant or scientific AI-assisted work, or when asked to document past work retrospectively.
---

# DSG provenance

Read `docs/provenance.md` for the guidance this skill implements and
`docs/provenance-record.md` for the template. Read `docs/provenance-examples.md`
if an illustration of the expected level of detail is useful.

Determine the documentation level from `docs/provenance.md` before writing
anything. For routine AI-assisted work, retain minimum provenance information
in the commit message or PR description, including AI attribution and
verification results. A separate record is not required.

Create or update a dedicated provenance record for significant or
scientific/reproducibility-sensitive AI-assisted work. Do not create a
record just because this skill was invoked.

## Continuous collection

When used while the work is happening, keep the record close to the actual
evidence instead of reconstructing it later:

- Note the agent tool/framework and model/model family as soon as they are
  known; do not wait until the end of the session to try to recall them.
- Record implementation decisions and any human correction or override at
  the point they happen, in enough detail that the reasoning survives even
  if the session transcript does not.
- Record verification results immediately after running them, quoting the
  exact command and outcome, not a paraphrase of what you expect it to say.
- For significant or scientific work, update the record under
  `docs/provenance-records/` as the task progresses rather than only at
  the end, so an interrupted session still leaves a usable partial record.
  For routine work, retain the minimum information in the commit or PR
  description.
- Preserve essential verification evidence using durable, versioned references. Identify temporary or expiring evidence and document any required archival action, following the retention guidance in docs/provenance.md.

## Retrospective reconstruction

When asked to document work that already happened without a continuous
record, reconstruct from available evidence rather than from memory of
"what probably happened":

- Use `git log`, `git show`, and `git diff` for commit messages, authorship,
  and the actual changed files.
- Use the linked pull request/issue text, review comments, and CI run
  results if accessible.
- Use existing docs (`docs/project-brief.md`, `docs/handoff.md`,
  `docs/deployment.md`) for decisions already recorded elsewhere — link to
  them, do not restate them.
- Do not invent a model name, prompt, or test result that cannot be
  confirmed from one of the above. A reconstructed record with honest gaps
  is more useful than a complete-looking one with fabricated detail.

## Verified vs. reconstructed vs. unavailable

Identify the evidence supporting significant factual claims using the
following classifications. Related claims may share an evidence reference:

- **Verified** — Supported by identifiable direct evidence, such as Git history, session metadata, test output, CI results, or an archived artifact. Identify the evidence source and distinguish between checks performed in the current session and checks documented by historical records.
- **Reconstructed** — Inferred or summarized from indirect or incomplete evidence. State the basis for the reconstruction and any material uncertainty.
- **Unavailable** — Insufficient evidence exists to establish the information. Record the gap explicitly rather than guessing.

Use `Not performed` for checks that were explicitly not executed,
`Not applicable` for irrelevant fields, and `Unresolved` for pending
decisions or actions.

Apply the same distinction to claims about the AI model or agent used: if
the exact model/version cannot be confirmed (e.g., a hosted platform that
does not expose it, or a session long past), record what is known and mark
the rest unavailable rather than naming a specific model or vendor from
assumption.

## Proportionality and boundaries

Match effort to the documentation level in `docs/provenance.md`; do not
expand a routine change into a full record, and do not under-document a
scientific/reproducibility-sensitive one. This skill does not depend on a
specific AI model, agent framework, or vendor, and does not require any
external service, database, or CI step — a filled Markdown file under
`docs/provenance-records/` is sufficient. Keep secrets, credentials, and
real customer data out of every field, per `AGENTS.md`; link to an
access-controlled system for anything sensitive instead of describing it
here.

Report which fields are verified, which are reconstructed, and which remain
unavailable; leave unavailable information visibly marked rather than
resolving it by assumption.
