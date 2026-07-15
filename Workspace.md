# Workspace

**Rail position 1 · `⌘1`** — the landing surface: what recovery achieved, how healthy the provenance is, and the door into every artifact.

## Before any recovery

You'll see **"No system yet"** and an outcome card reading *"No recovery yet — connect a target to recover structure, flows, and a provenance-tagged spec."* Click **"Connect a target"** to start [The Recovery Workflow](The-Recovery-Workflow).

## The outcome card

After recovery, the outcome card gives the honest headline:

- **"Full recovery"** — no gaps, no open findings; badge **Confirmed overall**.
- **"Recovery with open findings"** — findings exist but no gaps.
- **"Partial recovery"** — gaps exist; badge **InferredStrong overall**.

The body states the standard: *"A third party could re-specify the Confirmed core from the artifacts"* — followed by the open-findings count broken into **gaps**, **unsupported patterns**, and **no-evidence** items, *"listed explicitly rather than guessed."*

Two actions: **"Triage N gaps"** jumps to [Gaps & Drift](Gaps-and-Drift); **"Provenance & eval"** jumps to the [quality dashboard](Provenance-and-Eval). Triaging findings is how you raise recovery authority.

## Provenance health

Five summary cards: **Confirmed**, **Inferred Strong**, and **Inferred Weak** (each with its share of total facts), plus **Gap** and **Unsupported** register counts. These are a summary only — the full tier distribution, extractor coverage, and eval health live in [Provenance & Eval](Provenance-and-Eval).

## Artifacts

Six cards, one per compiled artifact; clicking any opens it in the [Spec Workbench](Spec-Workbench):

| Card | Contents |
|---|---|
| **user_stories.md** | Recovered capabilities and flows as user stories with acceptance criteria |
| **Flow dossiers** | One dossier per business flow: Mermaid sequence + provenance table |
| **US-TM.md** | The traceability matrix: stories ↔ criteria ↔ modules ↔ flows ↔ ADRs |
| **Topology / resource map** | The resource graph as diagram + table |
| **Gap register** | Every Gap node — the explicit slice recovery could not confirm |
| **ADR set + drift** | Found and recovered decisions, plus conflicts with actual behavior |

Each card carries two independent badges: **generation** ("Artifact generated" / "Not generated") and **recovery authority** — *authoritative* (no open findings), *partial* (open findings), or *inferred* (inferred facts present). The Gap register instead shows a single **"N open findings"** badge. A missing artifact says "Not generated" rather than disappearing.

## Utility cards

- **Unified graph** — live node/edge counts, and **"Clear graph"** (asks for confirmation: *"Clear all graph facts? Job history will be kept."*).
- **Endpoints** — every recovered HTTP endpoint with its method, path, and tier badge; click one to open its evidence.
- **Topology map** — the Mermaid source of the resource map with a **"Copy Mermaid"** button.
