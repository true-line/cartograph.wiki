# Settings

**Rail position 8 · `⌘8`** — *"Recovery tiers, providers, and egress. Cloud fails closed — nothing leaves the device unless a tier is explicitly opted in here."*

The banner at the top — **"Local core · on-device by default"** with the live egress label — is the summary of Cartograph's privacy posture. Everything below configures exceptions to it, and every exception fails closed.

## Recovery tiers

- **T0 — Deterministic** — *"Static parse, call graph, literal channel identity. Always local — never invokes an LLM."* Always on, marked with a lock; not configurable, by design.
- **T1 — Dynamic observation** — execution-derived evidence: traces, test runs, state exports. Local instrumentation only. Toggle on/off.
- **T2 — Semantic** — local embeddings and similarity over symbols and channels. Toggle on/off; provider selectable.
- **T3 — Agentic** — multi-step reasoning over assembled context. *"Propose-only — never overwrites T0/T1."* Toggle on/off; provider selectable.

Disabling a tier simply removes it from the escalation ladder — unresolved facts then stop at the highest enabled tier and become Gaps.

## Providers: local vs cloud

For T2 and T3 the provider choice is **"Local (Ollama)"** (default) or **"Cloud (opt-in)"**. Choosing cloud does *not* start sending data — it opens the consent flow:

1. **The disclosure.** Before consent can even be recorded, the panel must show the provider and pinned model id, the endpoint, and the estimated per-token cost. If the disclosure can't be loaded, consent is impossible: *"Consent disclosure unavailable — cloud consent cannot be recorded until the core provides it."* That's the fail-closed rule working.
2. **Standing consent.** **"Grant revocable consent"** records tier-level consent with a timestamp. This alone still sends nothing.
3. **Per-action approval.** Every individual cloud call additionally shows its **exact payload** — the redacted instructions and the precise evidence spans about to leave the device, with a payload hash — and asks you to **"Allow this action once."** The approval is bound to that hash; if the payload changes, it cannot be reused. **"Keep local"** declines and stays on-device.

## Revoking

Click **"Revoke consent"** at any time — or disable the tier, or switch its provider back to local. Any of the three returns that tier to local-only immediately. Egress tracking on the status bar reflects reality throughout.
