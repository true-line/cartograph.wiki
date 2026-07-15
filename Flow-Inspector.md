# Flows (Flow Inspector)

**Rail position 3 · `⌘3`** — trace each business flow hop by hop, *"with its tier, evidence, and explicit unresolved boundary."*

## Picking a flow

Use the **"Trigger source"** selector to choose a flow by its trigger. The header then shows the flow's id (`F-0001 · ‹trigger›`), a status badge, and the hop chain summary with the flow score.

Status badges:

- **VERIFIED** — every hop is Confirmed.
- **PARTIAL (N gaps)** — at least one hop is an explicit Gap.
- **INFERRED** — no gaps, but inferred hops are present.

## Reading the hop cards

The first card is the **TRIGGER**. Each following card shows the hop's kind (ENDPOINT, FUNCTION, CHANNEL, RESOURCE, COMPONENT, or GAP), its tier badge, the `source → destination` route, and its evidence reference.

- Click a normal hop to open its [evidence drawer](Evidence-and-Resolution).
- A **Gap hop** explains itself — *"Unresolved — ‹reason›. Attempted ‹tiers›."* — and clicking it opens the [Resolution Strategy](Evidence-and-Resolution#the-resolution-strategy-modal) so you can escalate it.

Zoom the cards with **− / Fit / +** (Fit sizes them to the container).

## Projections: verified-only vs best-effort

The **export-mode toggle** switches between the two projections defined by R-INT-5 (see [Concepts](Concepts#export-modes-verified-only-vs-best-effort)):

- **verified-only** — Inferred (weak) hops are *excluded* but the projection note counts them ("N hidden"), and the Gap node is always retained (R-INT-4). The hop counter shows "N of M hops shown."
- **best-effort** — Inferred (weak) hops appear, clearly annotated. In verified-only mode those same cards remain visible but grayed out and non-interactive, labeled *"Excluded in verified-only — InferredWeak."*

If a flow has no weak hops, the note says so: both projections are identical.

## The dossier

Every flow compiles to a **Mermaid + provenance dossier** — expand the collapsible section to read it, and use **"Copy ‹mode› dossier"** to copy the current projection. This is the same content that lands in the Flow dossiers artifact in the [Spec Workbench](Spec-Workbench).

## Empty state

*"No flows traced yet — ingest a repo with endpoints or event channels."*
