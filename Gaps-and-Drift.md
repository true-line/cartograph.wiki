# Gaps & Drift

**Rail position 5 · `⌘5`** — the open-findings register: *"the honest slice the deterministic core could not confirm."* Everything Cartograph refused to guess lives here, classified so you always know what kind of unknown you're looking at.

## The three lanes

The **Lanes** tab (default) keeps the three finding kinds strictly separate — see [Concepts](Concepts#gaps-vs-unsupported-patterns) for why this matters:

- **System gaps** — *"Hops the deterministic tier could not resolve. Each has a Resolution Strategy."* Every row shows its id (`G-01`, …), summary, and which tier is next in line ("T2 next"). **Click a gap** to open its [Resolution Strategy](Evidence-and-Resolution#the-resolution-strategy-modal) and escalate it.
- **Unsupported patterns** — *"Constructs no adapter covers yet — a tool limitation, not a System Gap. Reported honestly, never guessed."* Informational rows with file:line locations; these close when adapter coverage arrives, not by escalation.
- **No evidence found** — *"Questions recovery looked for and could not answer — absence is stated, not implied."*

## By escalation tier

The **"By escalation tier"** tab regroups the open gaps under **T1**, **T2**, and **T3** — whichever tier each gap is waiting on next. Use it to batch your escalation work ("run everything waiting on T2 first"). The footer restates the guarantee: *"T2/T3 escalations propose only — they never overwrite T0/T1 facts (R-INT-1)."*

## Drift

The **Drift** tab lists **ADR / code drift**: *"declared decisions the recovered behavior conflicts with — mapped to the offending edge, confidence preserved."* This is where a documented architecture decision meets contradicting reality.

## Typical triage loop

1. Start from Workspace's **"Triage N gaps"** button.
2. Work the **System gaps** lane top-down: open each gap's Resolution Strategy, run the recommended escalation (local first), and Accept or Reject the staged proposal.
3. Check **Unsupported patterns** — decide whether any construct matters enough to want adapter coverage for it.
4. Glance at **Drift** — each conflict is either stale documentation or a real regression; both are worth knowing.

As findings resolve, the Workspace outcome and recovery-authority badges improve accordingly.
