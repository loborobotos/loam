---
name: atlas
crop-type: climber              # takes shape on the engine-template trellis; attaches to whatever it renders
intended-yield: runnable-artifact   # a surface; designed here, built downstream
stage: seed
planted: 2026-07-05
updated: 2026-07-06
cross-pollinates: [commons, frontier-ledger, root-gauge, quantum-ledger]
---

## Question
How do we let humans *and* their agents see **any** seed, garden, or fork's evolving, modular state — its
evidence, its trends, its cross-pollination, and its holes — from one canonical source, so it can be
browsed, forked, rearranged, and honestly compared, **without any surface ever rendering a single scalar or
a hole as a zero**? The atlas is the garden's general lens; it is not the property of any one seed.

## The design
A **general surface**, not tied to one ledger. It renders any seed, whole garden, or fork from the **git
markdown as the single source of truth** — the app is a **pure projection**, so it cannot invent state the
source does not assert. Capabilities:

- **Browse and search** seeds; **per-seed pages** with the **falsifier front-and-centre** and honest status
  (claim-vs-finding shown distinctly, holes that **glow** rather than reading as a low bar).
- The **cross-pollination / fork-lineage graph** — the visual extension of `../self-map.md`.
- **Fork / rearrange-variables / private-or-open** controls, routed through `commons`'s germination and
  certification gate (a contribution enters as a proposal — a PR — never as merged state).
- A **symbiosis-comparison view** across forks — quality-diverse, evidence-based, contestable; **never a
  single "best score."**
- **Dual human/AI from one source:** the same records served to humans (rendered views) and to agents (MCP
  resources/tools + JSON-LD/PROV-O), so the two can never diverge; a hole's machine record is
  `{state: "no-instrument", reason}`, never `score: 0`.

**Exemplar render #1 is the `frontier-ledger`:** the atlas of the sixteen faculties in five bands — bands,
glow-for-holes, per-faculty distributions, and a frontier time-scrub in which a hole *stops glowing and
becomes a distribution* the moment it earns an independent instrument (never a rising aggregate needle). But
the same lens renders `root-gauge`, `commons`, or any forked garden. **Radar charts and scalar gauges are
explicitly forbidden** — a radar turns a hole into a low or broken spoke; a gauge is the crown-number.

Built downstream on `engine-template`. A **portability floor** collapses any view to a self-contained HTML
file in the `../crown-without-roots.html` idiom — inline CSS/JS, offline, accessible, holes still glowing —
so a static projection can never invent state even with the dynamic layer gone.

## Falsifier
Real only if every view is a **pure projection of the canonical markdown**: it renders the actual state of
whatever it maps (seeds, gardens, forks — stages, falsifiers, distributions, holes, lineage) with nothing
the source does not assert, and preserves each seed's falsifier, claim-vs-finding, and holes in *every*
surface (human, agent, JSON-LD, portable floor).

Falsified if it becomes a marketing surface — hides a falsifier or a hole, smooths a claim into a finding,
renders any single scalar (a "% conscious" or a "symbiosis score"), lets the human and machine views
diverge, or lets a contribution merge past the gate. **And it must be general:** if it can only render the
`frontier-ledger`, it is not the atlas.

## How it would run
Downstream only, grafted onto `engine-template`. Runtime shape: Next.js (App Router, streaming) for the
static shell + streamed dynamic parts; **Observable Plot** for accessible, CVD-safe charts (with `visx`/D3
for the bespoke cross-pollination graph, the glow, and the time-scrub); **WCAG data-table twins** behind
every chart, which double as the voice/agent text surface; GitHub integration for fork and contribute; MCP +
JSON-LD/PROV-O for the machine surface; static export with the single-file fallback as the floor. The garden
holds the design and the graft interface (the content schema, the honesty tests, the MCP contract); nothing
runs here.

## Frontier sources
- Observable, *avoid radar charts*; missing-data-visualization research — holes must read as holes, never
  as zero. **finding.**
- Next.js (App Router / PPR / streaming), Observable Plot / visx / D3, Model Context Protocol, W3C PROV-O /
  JSON-LD — the render + machine-surface stack; maturity varies (Plot/D3/PROV mature; MCP fast-moving —
  pin a version). **finding (that they exist and are used).**
- Quality-diversity (MAP-Elites) — the honest, non-scalar basis for the symbiosis-comparison view. **finding.**
- `../crown-without-roots.html` — the garden's existing single-file, accessible idiom the floor mirrors.

## Cultivation log
- 2026-07-05 — Planted. Born from `frontier-ledger`'s need for a surface, but deliberately generalized:
  the atlas is the garden's **general** honest lens, not frontier-exclusive (its own falsifier says so —
  "if it can only render the frontier-ledger, it is not the atlas"). It is the face through which `commons`
  is browsed, forked, and symbiosis-compared, and it subsumes what an earlier sketch called a whole-garden
  "greenhouse" into one concept. Single source of truth is the git markdown; the app is a pure projection;
  holes glow, no scalar renders. Built downstream. `frontier-ledger` is exemplar render #1.
- 2026-07-06 — Cross-pollination link added: `quantum-ledger` (planted this session) is the atlas's first
  **out-of-domain** exemplar candidate — a garden component that is neither the frontier-ledger nor a
  consciousness seed. Whether the atlas can render it honestly (holes glow, claim-vs-finding preserved, the
  new `finding-reverted-to-claim` state shown as certification-history) is a direct test of the atlas's own
  falsifier ("if it can only render the frontier-ledger, it is not the atlas"). No design change here.
