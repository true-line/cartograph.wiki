# The Recovery Workflow

Recovery is a three-step flow: **Connect → Preflight → Recover**. You enter it from the Workspace surface via **"Connect a target"** (first run) or **"Re-ingest"** (subsequent runs). The Workspace rail entry stays highlighted throughout; the breadcrumb shows which step you're on.

## Step 1 — Connect a target

Pick one of three source kinds and fill in the **Target** field:

| Source | Target format |
|---|---|
| **GitHub** | `https://github.com/owner/repo` |
| **Local folder** | `/path/to/project` |
| **System manifest** | `/path/to/cartograph.system.toml` — declares several repos to be recovered as one system |

The reassurance strip on this screen is literal: *"Local-only preflight. Nothing leaves the device unless you opt a tier into cloud in Settings."*

Click **Preflight** to continue (it's disabled until the core is connected and a target is entered).

## Step 2 — Preflight checks

Preflight detects languages, frameworks, and adapter coverage **locally, with 0 bytes egress**, before any recovery runs. For a local folder you get the report immediately; for a GitHub URL or a system manifest you'll see **"Detection deferred"** — detection runs against the local clone at the start of recovery, still fully on-device.

The report has four cards:

- **Languages** — each detected language with its file count and covering adapter. A `✓` means an adapter covers it; a `~` with *"no adapter — surfaces under Unsupported patterns"* means that language will be reported honestly rather than half-parsed.
- **Frameworks & adapters** — detected framework markers.
- **Potential system gaps** — places where *evidence exists but is not statically resolvable* (for example, a runtime-computed channel name). These are predicted **System Gaps**: after recovery each one gets an explicit Gap with a Resolution Strategy — never a guess.
- **Unsupported patterns** — constructs *no adapter covers yet* (for example, a WASM module or inline `eval()`). This is a **tool limitation, not a System Gap**; recovery proceeds around them and lists them explicitly.

That distinction — gap vs unsupported — carries through the whole app. See [Concepts](Concepts#gaps-vs-unsupported-patterns).

Click **"Run full recovery"** to proceed. (**"Structure only"** — tier-selective recovery — is visible but not yet enabled.)

## Step 3 — Recover

Recovery runs as a **durable job** with a live stage line:

1. **Scanning sources**
2. **T0 parse — call graph & endpoints**
3. **Loading the graph**
4. **Adapters, channel identity & flow tracer**

You can click **"Run in background"** at any time — the work moves to the [Jobs](Jobs) surface and the UI stays fully usable. Durable means durable: if the app restarts mid-recovery, the job survives and can be resumed from Jobs.

On success you land back on [Workspace](Workspace) with the recovery outcome. On failure you'll see the error with **Back** (to Connect) and **"View in Jobs"** for the full failure detail.

## What recovery covers

The deterministic tier (T0) recovers, with cited evidence, across five layers:

- **Server / client code** — TypeScript, Python, Go: modules, symbols, call graph, HTTP endpoints.
- **Infrastructure** — Terraform: resources, triggers, IAM grants.
- **Events** — event channels and their producers/consumers, stitched by literal channel identity.
- **Client platform surfaces** — WebExtension manifests (contexts, commands, permissions), browser messaging channels, IndexedDB data models.

Anything beyond deterministic proof is either escalated (T1–T3, with your consent where required) or recorded as a Gap. Re-ingesting the **same commit** always yields an identical graph — see the determinism note on [Provenance & Eval](Provenance-and-Eval).

## Re-ingesting

Run **"Re-ingest"** from Workspace after the code changes. Re-ingest is incremental (unchanged files are reused) and idempotent: your Accept/Reject curation decisions re-apply automatically as long as the underlying evidence still holds.
