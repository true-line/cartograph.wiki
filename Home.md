# Cartograph User Guide

Cartograph recovers the **specification of an existing system** from its repositories. Point it at a codebase and it rebuilds structure, business flows, data model, security facts, and architecture decisions as a provenance-tagged knowledge graph across five layers — infrastructure, cloud, server, events, and client — then compiles official spec artifacts you can read, curate, and export.

The core principle is **truth semantics**: every recovered fact carries a confidence tier and full provenance (the exact file, byte span, and commit it came from). Cartograph never guesses — anything it cannot prove becomes an explicit, escalatable **Gap** instead of a plausible-looking assertion.

Everything runs **local-first**. No byte leaves your device unless you explicitly opt an analysis tier into a cloud provider in Settings, and even then every call requires a per-payload approval.

> This guide describes Cartograph **v0.3.x**. It doubles as the app's help content — each page below maps to one surface or concept.

## Start here

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Install, first launch, the shell, keyboard shortcuts |
| [The Recovery Workflow](The-Recovery-Workflow) | Connect → Preflight → Recover, end to end |
| [Concepts](Concepts) | The escalation ladder (T0–T3), integrity rules, gaps, provenance, export modes |

## The surfaces

In rail order (jump to any with `⌘1`–`⌘8`, or `⌘K` for the command palette):

| # | Surface | What it's for |
|---|---|---|
| 1 | [Workspace](Workspace) | Recovery outcome, provenance health, and the artifact index |
| 2 | [Atlas](Atlas) | The unified topology graph across all five layers |
| 3 | [Flows](Flow-Inspector) | Trace each business flow hop by hop, with projections |
| 4 | [Spec Workbench](Spec-Workbench) | Read the official artifacts, curate inferred assertions, export |
| 5 | [Gaps & Drift](Gaps-and-Drift) | The open-findings register: gaps, unsupported patterns, drift |
| 6 | [Provenance & Eval](Provenance-and-Eval) | Tier distribution, extractor coverage, quality gates, determinism |
| 7 | [Jobs](Jobs) | Durable background work — cancel, retry, resume |
| 8 | [Settings](Settings) | Recovery tiers, providers, and cloud-egress consent |

Two panels appear on every surface and get their own page: the read-only **evidence drawer** and the **Resolution Strategy** modal — see [Evidence and Resolution](Evidence-and-Resolution).

## When something looks wrong

See [Troubleshooting & FAQ](Troubleshooting-and-FAQ) — including what "Gap" vs "Unsupported pattern" means, why an export hides hops, and what the determinism note is telling you.

## Reading the tiers at a glance

| Code | Tier | Meaning |
|---|---|---|
| `T0`/`T1` | **Confirmed** | Proven by static parse or observed execution evidence |
| `T2` | **Inferred (strong)** | Local semantic match, eval-gated |
| `T3` | **Inferred (weak)** | Bounded agent proposal, human-accepted |
| `GAP` | **Gap** | Deterministic recovery stopped — stated explicitly, never guessed |

The in-app **Legend** button (top right of the header) shows this same table plus the node-shape and edge conventions.
