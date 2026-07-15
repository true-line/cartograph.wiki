# Concepts

Five ideas explain almost everything you see in Cartograph: the escalation ladder, confidence tiers, the integrity rules, gaps, and provenance. Master these and every badge, lock, and register in the app becomes self-explanatory.

## The escalation ladder (T0 → T3)

Every fact is produced by the **lowest tier that can establish it**; higher tiers only run on what lower tiers leave unresolved. The preference order is always *deterministic > dynamic > semantic > agentic*.

| Tier | Name | How it works | Confidence ceiling |
|---|---|---|---|
| **T0** | Deterministic | Static parsing, type/import/call graphs, IaC analysis, literal channel-identity matching. **Never calls an LLM.** Always on, always local. | Confirmed |
| **T1** | Dynamic | Execution-derived evidence: Terraform/Pulumi state, test runs, OpenTelemetry traces, captured logs. Local instrumentation only. | Confirmed (by observation) |
| **T2** | Semantic | Local embeddings and similarity matching over symbols, channels, and docs. Eval-gated. | Inferred (strong) |
| **T3** | Agentic | A bounded agent reads the surrounding code and evidence and **proposes** a resolution with cited evidence. Propose-only. | Inferred (weak) |
| — | **Gap** | None of the above could resolve it. An explicit Gap node with a stated reason. | Gap |

For each unresolved hop the engine tries T0, then T1, then T2, then T3 — first success wins — and if nothing succeeds, it emits a **Gap** and truncates that branch rather than inventing a connection.

**Consent:** T0 and T1 are purely local and need no consent. T2 and T3 default to a local model (Ollama); pointing either at a cloud provider is opt-in per tier in [Settings](Settings), fails closed, and every individual cloud call still requires a per-payload approval showing the exact bytes leaving your device.

## Confidence tiers

Every node and edge carries one of four confidence tiers, shown everywhere as a badge (color *plus* label and code — never color alone):

- **Confirmed** — established by T0 or T1. The bedrock.
- **Inferred (strong)** — a T2 semantic match that passed the eval gate.
- **Inferred (weak)** — a T3 agent proposal, admitted only when accepted (by you) or above the eval floor.
- **Gap** — explicitly unresolved, with the reason recorded.

## The integrity rules (R-INT-1 … R-INT-5)

Five rules keep the recovered spec honest. You'll see them cited by name in the UI:

1. **R-INT-1 — Inference never overwrites proof.** T2/T3 can only fill unresolved slots; they may never overwrite or upgrade a T0/T1 fact. This is why Confirmed assertions in the Spec Workbench are locked read-only.
2. **R-INT-2 — Tier is always visible.** Every fact renders its producing tier and confidence distinctly; inferred content is never visually or structurally indistinguishable from confirmed content.
3. **R-INT-3 — Agents propose, humans decide.** T3 output arrives as a **staged proposal** you explicitly Accept or Reject; agents have no write access to confirmed facts.
4. **R-INT-4 — Partial flows stay partial.** A flow with any unresolved hop is emitted as *partial with a Gap node*, never silently completed. Even the verified-only projection retains the Gap.
5. **R-INT-5 — Exports declare their strength.** *Verified-only* export emits only Confirmed + Inferred-strong content with all Gaps listed; *best-effort* additionally includes Inferred-weak content, clearly annotated.

## Gaps vs unsupported patterns

Two different kinds of "couldn't recover it", and the app never conflates them:

- A **System Gap** means *evidence exists but isn't statically resolvable* — e.g. a channel name computed at runtime. Gaps are **escalatable**: each carries a Resolution Strategy that can run T1/T2/T3 and stage a proposal.
- An **Unsupported pattern** means *no adapter covers that construct* — a **tool limitation, not a System Gap**. It is reported honestly in its own lane and is resolved by adapter coverage (a future gated adapter), not by escalation.

There's also a third lane, **No evidence found**: questions recovery looked for and could not answer — absence stated, not implied.

## Provenance

Every fact records: its producing **tier**, its **confidence tier**, its **evidence spans** (repository, file path, exact byte range, commit SHA), the **extractor id** that produced it, and a **content hash**. The content hash is what makes re-ingest idempotent, curation decisions durable, and determinism checkable — re-ingesting the same commit must produce identical hashes.

Click any fact anywhere in the app to open the read-only [evidence drawer](Evidence-and-Resolution) and see all of this, including the highlighted source span itself.

## Export modes: verified-only vs best-effort

Both the Flow Inspector and the Spec Workbench offer the same two projections:

- **verified-only** — only Confirmed and Inferred (strong) content, with every Gap still listed (R-INT-4/R-INT-5). Inferred (weak) hops are excluded but counted ("*N hidden*"). This is the projection to hand a third party.
- **best-effort** — additionally includes Inferred (weak) content, clearly annotated and visually distinct. T2/T3 proposals below the eval-gate precision floor are excluded even here.

A flow's overall status follows the same logic: **Verified** (all hops Confirmed), **Partial** (any Gap), or **Inferred** (otherwise).
