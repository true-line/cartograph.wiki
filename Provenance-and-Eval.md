# Provenance & Eval

**Rail position 6 · `⌘6`** — the quality dashboard: *"tier distribution, extractor coverage, paired-eval quality gates, and evidence health over time."* Read-only; this surface is where you audit how trustworthy the recovery is.

## Tier distribution

A stacked bar of every graph fact by confidence tier — **Confirmed**, **Inferred Strong**, **Inferred Weak**, **Gap**, **Unattributed** — plus the **Unsupported** count, explicitly marked *"(register finding, not a graph fact)"* so the two are never conflated. A healthy recovery is dominated by Confirmed; a growing inferred share tells you how much of the spec rests on T2/T3.

## Extractor coverage

One row per extractor (e.g. the TypeScript, Terraform, or WebExtension adapters) with its coverage bar and fact count. Use this to see which adapter produced what — and to notice when a layer you expected contributed nothing.

## Paired-eval quality gate (T2/T3)

Semantic and agentic output only joins exports if it clears a **paired-eval precision floor**. Each provider card shows **GATE PASS** or **BELOW FLOOR** with its precision, recall, floor, and how many proposals were admitted. A provider below the floor has its proposals excluded from best-effort exports automatically — the gate, not optimism, decides.

## Evidence health over re-ingests

A stacked history of your last ingests (per commit, with each run's content hash), ending in the **determinism note**:

- *"Determinism verified…"* — repeated ingests of the same commit carried identical content hashes. This is the proof that recovery is reproducible.
- *"Determinism violated…"* — the same commit produced a different hash. **Investigate before trusting exports** — this should never happen and indicates a bug worth reporting.
- Before any repeat ingest, the note simply states the invariant to expect.
