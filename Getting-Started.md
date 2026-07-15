# Getting Started

## What Cartograph is (and is not)

Cartograph is a desktop app that **recovers a specification** from an existing system's repositories: user stories, flow dossiers, a topology map, a data model, ADRs, security findings, and — crucially — an honest register of everything it could *not* confirm. The goal is a spec good enough that a third party could re-specify the system from the artifacts alone.

It is deliberately **not**:

- a code editor or IDE — source views are navigation only, never editable;
- a code generator — the output is a specification, full stop;
- a runtime observability platform — it consumes traces and state exports if you have them, but deploys nothing into production;
- a multi-user backend — v1 is a single-user, local-first desktop app.

## Install

Download the signed, notarized macOS build from the project's **GitHub Releases** page and drag it into Applications. Releases are cut from reviewed version PRs, so each `vX.Y.Z` tag corresponds to an auditable changelog entry.

## First launch

You'll land on the **Workspace** surface showing **"No system yet"**. The status bar (bottom) tells you the app's state at all times:

- **`core vX.Y.Z`** — the local analysis core is up. You're ready.
- **`connecting…`** — the core is still starting.
- **`browser preview — no core`** — you're running the UI without the desktop core (e.g. a dev preview); ingest and curation are unavailable.

The right side of the status bar always shows the **egress line** — by default **"Local-only · 0 bytes egress"**. This is live and honest: it only changes if you explicitly opt a tier into cloud in [Settings](Settings).

To recover your first system, click **"Connect a target"** and follow [The Recovery Workflow](The-Recovery-Workflow).

## The shell

- **Navigation rail** (left) — the eight surfaces in fixed order, plus the command-palette launcher at the bottom.
- **Header** — breadcrumb (system name › surface), the **Legend** button (tier colors, node shapes, edge styles), and a **scope chip** showing what you're currently looking at: **"Whole system"**, **"Single evidence trail"** (a fact is selected), or **"Atlas · ‹layer›"** (a layer filter is active).
- **Status bar** (bottom) — activity spinner and status text, core version badge, and the egress line.
- A thin **progress bar** appears across the top whenever background work is running; the UI never blocks on long work.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `⌘K` (`Ctrl+K` on Windows/Linux) | Open the command palette ("Go to surface") |
| `⌘1` … `⌘8` | Jump straight to surfaces 1–8 in rail order |
| `↑` / `↓`, `Enter` | Navigate and confirm inside the palette |
| `Escape` | Close the palette, the evidence drawer, or the Resolution Strategy modal |

## If a surface crashes

Each surface is isolated: you'll see **"This surface failed to render"** with a **Retry** button, and the rest of the app keeps working. Switch surfaces or retry; if it recurs, note the error text and file an issue.
