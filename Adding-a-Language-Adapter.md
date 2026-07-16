# Adding a Language Adapter

Cartograph recovers a spec by turning source code into a graph of Confirmed
(T0) facts — files, symbols, imports, call graphs, endpoints. Coverage is
per-language, via *adapters*. If Cartograph doesn't parse a language you care
about yet, this page is how you fix that — including how to have an AI
assistant do most of the scaffolding.

The full technical reference lives in-repo, versioned with the code it
describes: [`docs/adapters/AUTHORING_GUIDE.md`](https://github.com/qwts/cartograph/blob/main/docs/adapters/AUTHORING_GUIDE.md).
This page is the narrative overview; read the guide before you start writing
anything.

## The short version

There are two ways to add coverage, and one of them needs nothing from a
maintainer:

- **A sandboxed WASM plugin.** Write a small guest crate (any language that
  compiles to a `wasm32-wasip2` component), following a documented contract,
  prove it against a golden corpus you supply, drop it into
  `.cartograph/adapters/`, gate and enable it from Settings. No PR into this
  repo required. **This is the path for a new language nobody's covered yet
  — use this one.**
- **A compiled-in crate.** The way Cartograph's core languages (TypeScript,
  Python, Go, Java, Terraform) ship today. Needs a maintainer PR, since it's
  native code linked into the trusted core. Reserved for extending a
  language family an existing crate already owns — e.g. Cartograph's
  JavaScript coverage isn't a separate adapter at all, it's the existing
  TypeScript crate's grammar parsing `.js`/`.jsx` directly, because plain JS
  parses cleanly as a syntactic subset of TypeScript.

If you're not sure which applies, check `INSTALLED_ADAPTERS` and
`PLANNED_ADAPTERS` in `crates/ingest/src/preflight.rs` — that's the single
registry both Preflight and Settings read from, so it's always accurate
about what's covered and what's a known, named gap.

## Why the plugin path exists

Every adapter used to mean a new Rust crate landing in the core repo — fine
for the handful of languages the maintainers commit to, a real bottleneck
for the long tail. [ADR-0017](https://github.com/qwts/cartograph/blob/main/docs/adr/ADR-0017-runtime-wasm-adapter-plugins.md)
changed that: a plugin runs inside a `wasmtime` sandbox with no filesystem,
no network, no ambient clock, and hard fuel/memory/time bounds, so it can be
written and shipped by anyone without expanding what the trusted core has to
review. A **conformance gate** — your golden corpus, run twice, checked for
exact and deterministic output — is what stands in for code review before a
plugin is ever allowed to touch a real ingest.

This is genuinely working end to end today: discovery, gating, enabling,
routing, and Preflight-finding closure all have real, passing tests behind
them. What's *not* built yet is in-app generation of the plugin itself —
you (optionally with an AI assistant, per the guide's suggested workflow)
still author it outside the app and drop the finished artifact in.

## Where to start

1. Read [`docs/adapters/AUTHORING_GUIDE.md`](https://github.com/qwts/cartograph/blob/main/docs/adapters/AUTHORING_GUIDE.md)
   in full — it has the exact contract, sandbox limits, golden-corpus
   format, and a suggested AI-assisted workflow.
2. Fork `crates/adapters-plugin-host/tests/fixtures/ok-adapter` — a minimal,
   complete, working example — rather than starting from a blank crate.
3. If you're working with Claude Code against this repo, the
   `add-language-adapter` skill (`.claude/skills/add-language-adapter/`)
   walks through the same steps interactively.

Traceability applies here like everywhere else in this project: a new
adapter needs an AC in `docs/user_stories.md`, a US-TM row, and a
`docs/test-map.md` entry before its PR (or, for a plugin, before you'd
consider it "done" even without a core-repo PR — the same discipline that
keeps the rest of this project honest applies to contributions too).
