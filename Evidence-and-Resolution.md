# Evidence and Resolution

Two panels follow you across every surface: the **evidence drawer** (read the proof behind any fact) and the **Resolution Strategy modal** (escalate a gap). Together they are how you interrogate and improve the recovered spec.

## The evidence drawer

Click any fact anywhere — an Atlas node or edge, a flow hop, an endpoint row, a gap — and the drawer slides in from the right (resizable; `Escape` closes it). It is titled honestly: **"Evidence · read-only."**

What it shows:

- The fact's name and **tier badge**, and for non-Confirmed facts a one-line *why*: a Gap is *"evidence exists but is not statically resolvable — listed explicitly, never guessed"*; an inferred fact was *"proposed by a higher tier with cited evidence; it never overwrites T0/T1."* Expand **"Why this tier?"** for the fuller explanation.
- The **source span itself** — the actual code, with the evidencing bytes highlighted and line numbers in the gutter. If the file moved since ingest, the drawer says so and falls back to span metadata.
- The **Provenance table** — tier, confidence, extractor id, file, byte span, commit SHA, and the full content hash (with a copy button). This is the complete audit trail for one fact.
- **Supporting evidence** — when a fact has multiple evidence spans, each is listed and clickable.
- For Gap facts, an **"Open Resolution Strategy"** button leads to escalation.

The footer restates the ground rule: *"Source navigation is read-only. T2/T3 never overwrite or masquerade as T0/T1."*

## The Resolution Strategy modal

Opened from a gap row in [Gaps & Drift](Gaps-and-Drift), a gap hop in [Flows](Flow-Inspector), or the drawer's CTA. The kicker says what it is: **"Resolution Strategy · propose-only."**

For each gap it lays out:

- **Why deterministic recovery stopped** — the exact stop reason.
- **The escalation ladder so far** — which tiers were already attempted, and the reminder that T2/T3 never overwrite T0/T1 (R-INT-1).
- **Required evidence** — the citations any resolution must rest on, and the *closed candidate set*: the model can only choose among allowed candidate targets, never invent one.
- **Strategy cards** — each available run (Local or Cloud, with tier and provider) showing its real costs up front: egress bytes, estimated dollar cost per run, latency, privacy, and what the result would mean for exports.

### Running an escalation

- **"Run locally"** starts immediately as a durable job.
- **"Review exact payload…"** (cloud) never sends on first click. It opens the **egress consent dialog** — *"Cloud egress · one action only"* — showing the tier, action, redaction count, payload hash, the full system instructions and task prompt, and every evidence span about to leave the device. **"Allow this action once"** approves exactly that payload (the approval dies if the payload changes); **"Keep local"** declines.

### The staged proposal

A successful run produces a **staged proposal** — the proposed edge with its annotation and tier. It *never joins the spec on its own*: the cited evidence and the original Gap are preserved until you click **"Accept as ‹tier›"** or **"Reject."** Your decision is recorded durably — *"Re-ingest re-applies it while the evidence basis holds."*
