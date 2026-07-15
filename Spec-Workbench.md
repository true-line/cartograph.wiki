# Spec Workbench

**Rail position 4 · `⌘4`** — *"Review official artifacts, curate inferred assertions, and export without obscuring provenance."* This is where the recovered spec becomes a deliverable.

## The layout

- **Artifact nav** (left) — every compiled artifact with a summary chip: user-story count, traceability links, dossier hops, ADR count, or (for the gap/drift/security registers) an alert-toned finding count.
- **Artifact detail** (center) — the artifact's source, with **"Copy artifact"**.
- **Assertions** — beneath the source, every graph-backed assertion in the artifact with its tier badge and inline provenance: producer tier, extractor, content hash, and evidence spans (or *"None recorded — treated as unresolved"*).
- **Curation log** — every Accept/Reject/Annotate decision you've recorded.

A summary row keeps the totals in view: artifacts, visible assertions, gaps, drift findings, security findings.

## The T0 lock — what you can and cannot edit

The banner states the rule: *"Confirmed (T0/T1) assertions are read-only; only proposed T2/T3 assertions can be curated (R-INT-1)."*

- **Confirmed assertions** are locked: Accept/Reject/Annotate render disabled with the note *"Confirmed T0 — locked, read-only."* Deterministically proven facts are not a matter of opinion; nothing in the app (including you, including an agent) can overwrite them.
- **Inferred (T2/T3) assertions** are curatable: **Accept**, **Reject**, or **Annotate** (annotation requires a note — *"Add evidence-backed context…"*). An assertion with no recorded evidence cannot be curated at all.
- **Gap assertions** offer no curation — a gap is resolved through its [Resolution Strategy](Evidence-and-Resolution#the-resolution-strategy-modal), not edited away.

Decisions persist and **re-apply on re-ingest** via the assertion's content hash, as long as the underlying evidence still holds.

## Exporting

Choose the projection with the **export-mode toggle** — **verified-only** or **best-effort** (see [Concepts](Concepts#export-modes-verified-only-vs-best-effort)) — then click **"Export bundle"** to download `cartograph-spec-‹mode›.json`. The bundle carries full provenance either way; the mode only controls whether Inferred (weak) content is included (annotated) or excluded (with gaps still listed).

## Empty state

*"No compiled spec is available — connect to the core and ingest a repository set."*
