# Troubleshooting & FAQ

## Status & connection

**The status bar says "browser preview — no core".**
You're running the UI without the desktop analysis core (typically a dev preview). Ingest, curation, and settings changes are unavailable; run the desktop app for the full experience.

**"Preflight" / "Run full recovery" is disabled.**
The core isn't connected yet (status shows "Connecting…"), or the target field is empty. Wait for `core vX.Y.Z` to appear in the status bar.

**A surface shows "This surface failed to render".**
The surface crashed but the app is fine — click **Retry** or switch surfaces. If it recurs, file an issue with the error text shown.

## Findings & tiers

**What's the difference between a Gap and an Unsupported pattern?**
A **Gap** = evidence exists but isn't statically resolvable — escalatable via its Resolution Strategy. An **Unsupported pattern** = no adapter covers the construct — a tool limitation, resolved by adapter coverage, not escalation. The app never converts one into the other. See [Concepts](Concepts#gaps-vs-unsupported-patterns).

**Why is a language marked "no adapter — surfaces under Unsupported patterns"?**
Preflight detected source files in a language no adapter covers yet. Recovery proceeds around them and reports them honestly instead of half-parsing.

**Why can't I edit or reject a Confirmed assertion in the Spec Workbench?**
By design (R-INT-1): Confirmed facts are deterministically proven from cited source spans and are locked read-only. Curation exists for *inferred* (T2/T3) proposals only. If a Confirmed fact looks wrong, its evidence span will show you why it was asserted — and if the code changed, re-ingest.

**Why did a flow hop disappear when I switched to verified-only?**
Verified-only excludes Inferred (weak) hops per R-INT-5 — the projection note counts them ("N hidden") and the cards remain visible but disabled. Switch to best-effort to include them, clearly annotated.

**Why does my export still list gaps?**
Always, in both modes — that's R-INT-4/R-INT-5. A spec that silently dropped its unknowns would be a guess, not a spec.

## Escalation & cloud

**I chose a cloud provider but nothing is being sent.**
Correct — choosing cloud only opens the consent flow. Data can flow only after (1) the disclosure loaded, (2) you granted standing consent for the tier, and (3) you approved the exact payload of the specific call. Each step fails closed.

**"Consent disclosure unavailable — cloud consent cannot be recorded."**
The core couldn't provide the provider disclosure (model id, endpoint, pricing). This is fail-closed behavior, not a bug in your setup — no consent is possible until the disclosure loads.

**A strategy card shows no Run button.**
Its `unavailable_reason` is shown instead — commonly the tier is disabled in Settings or the provider isn't configured. Enable the tier / configure the provider and reopen the gap.

**I accepted a proposal — where did it go?**
It joined the graph at its stated tier (Inferred strong/weak) and now appears in artifacts, flows, and exports per the projection rules. The original evidence and decision record are preserved; re-ingest re-applies your decision while the evidence holds.

## Jobs & data

**Recovery was interrupted when the app closed.**
Open [Jobs](Jobs) — the job survived with status *interrupted*; click **Resume**.

**The determinism note says "Determinism violated in this history".**
A repeated ingest of the same commit produced a different content hash. That should never happen: don't trust exports until it's understood, and please file an issue with the two ingest entries shown.

**What does "Clear graph" delete?**
All graph facts — but job history is kept (the confirmation says so). Your next ingest starts from a clean graph.

**Does re-ingesting lose my Accept/Reject decisions?**
No. Decisions are keyed to content hashes and re-apply automatically as long as the underlying evidence still holds. If the evidence changed, the decision is not blindly re-applied — the assertion returns for fresh review.

## Getting help

- This wiki is the canonical user guide (an in-app Help surface is planned — it will mirror these pages).
- Bugs and requests: open a GitHub issue on the repository.
