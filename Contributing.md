# Contributing

This is the canonical contributor and agent workflow guide.
`CONTRIBUTING.md` in the repo is a pointer stub to this page. Agent-facing
invariants live in-repo in `AGENTS.md` (versioned, gates PRs); this page is the
narrative version for humans.

## The one rule

**Every change is traceable.** Work starts from an issue, lands through a
gated PR, and maps to a user story / acceptance criterion (or is explicitly
process work). If you can't say which US/AC a change serves, the change isn't
ready.

## Workflow

1. **Find or create the issue.** Issues + the project board are the canonical
   tracker. Milestones M0–M10 mirror SPEC-00 §14, each with an explicit exit
   gate. Templates: user story, task, bug.
2. **Branch** — `feat/…`, `fix/…`, `chore/…`, `docs/…`. Never commit to `main`
   (ruleset enforces PRs, linear history, and green checks).
3. **Spec before code.** Behavior change → update `docs/user_stories.md` and
   `docs/US-TM.md` in the same PR. Architectural decision → new ADR in
   `docs/adr/` (Status/Date/Deciders · Context · Decision · Consequences ·
   Alternatives ≤3).
4. **Open the PR** with `Closes #N` in the body — merged PRs close their
   issues automatically (`close-linked-issues` workflow).
5. **Gates must be green.** Today: the docs & traceability check
   (`node scripts/check-traceability.mjs`). From M0: Rust gates
   (`cargo fmt --check`, `clippy -D warnings`, `cargo test`) and frontend
   gates (lint, typecheck, unit tests, build). Gates are ratchets: they only
   get stricter.
6. **Merge** — squash or rebase (linear history). Branches auto-delete.

## Working with agents

This project is built agent-first. Point your agent at `AGENTS.md`; it holds
the product invariants (escalation ladder, R-INT-1..5, non-goals) that code
review enforces. Agents follow the same workflow as humans — same issues, same
gates, same traceability. Agent-authored PRs are welcome; unverifiable
assertions are not (that's true for the product *and* the process).

## Product invariants (short form)

Cartograph's integrity spine: facts are produced by the lowest tier that can
establish them (T0 deterministic > T1 dynamic > T2 semantic > T3 agentic);
inferred is never presentable as confirmed; unresolved hops become explicit
Gap nodes; agents propose, never write confirmed facts. Full rules: SPEC-00 §2.

## Decision log

Decisions of record live in `docs/adr/`. The index is in `docs/US-TM.md`.
Notably, ADR-0007 governs the SDLC itself: GitHub Issues are the canonical
tracker, specs/ADRs stay in-repo, narrative process docs live here in the
wiki, and product scope stays SPEC-00 v1 until a superseding ADR.
