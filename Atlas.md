# Atlas

**Rail position 2 · `⌘2`** — the unified topology graph: *"Five layers, one provenance-bearing graph. Select any entity for read-only evidence."*

## Reading the canvas

Shape and style encode meaning (the header's **Legend** button shows the same key):

- **Rectangle** — service / component
- **Diamond** — gateway / channel
- **Octagon, dashed red** — a Gap node
- **Solid edge** — confirmed relation; **dashed (animated) edge** — inferred or gap relation

With the **"Confidence overlay"** toggle on (the default), nodes and edges are colored by confidence tier; toggle it off for a neutral view. Colors are never the only signal — every element also carries its tier code.

## Bands and clusters

Nodes are laid out in **labeled architecture bands** — Infrastructure, Cloud, Server, Events, Client (plus Unclassified for anything else) — so cross-layer structure reads top-to-bottom without any manual arrangement. Placement is deterministic: the same recovery always produces the same layout.

On large graphs (200+ nodes) the Atlas opens **collapsed**: each band shows cluster boxes (grouped by repo and module, labeled `name · count`) instead of thousands of individual nodes, and relations between collapsed clusters aggregate into a single `N relations` link. To drill in:

- **Click a cluster box** (or its chip in the "Collapsed clusters" index below the canvas) to expand it in place.
- **Click an aggregated relation** to expand both clusters it connects.
- **Expand all clusters / Collapse clusters** buttons in the legend row switch the whole view at once.

The status line always tells you where you are: `N nodes · M edges · K of L clusters collapsed`.

## Filtering by layer

The layer toolbar filters the canvas: **All layers · Infrastructure · Cloud · Server · Events · Client**. The active filter appears in the header scope chip ("Atlas · ‹layer›"). An empty layer states it plainly: *"No graph facts in this layer."*

A live counter shows exactly what's rendered: *"N nodes · M edges."*

## Navigating

- **Scroll / pinch** to zoom, drag to pan — panning is optional; the banded layout is readable as rendered.
- Click any **node** to open its read-only [evidence drawer](Evidence-and-Resolution) — the exact source span that proves it exists.
- Click any **edge** (or its chip in the relations index) for the relation's evidence.
- Below the canvas, the **"Visible entities"** and **"Visible relations"** indexes list what's on screen (up to 24 each, with a "+N more on canvas" tail) — useful for finding a node by name, and each relation chip is prefixed with its tier code (`T0`…`T3`, `GAP`).
