# Self-map — the garden's anatomy

A living map of how Loam is laid out. **Keep it current:** when the structure changes, update this
file in the same breath. For a lab that means to architect itself, modelling its own shape is part
of the work.

## Layout

```
garden/
  RULES.md          — the constitution: what Loam is, the seven rules, what a seed is, crop-types
  self-map.md       — this file: the garden's living anatomy
  soil.md           — the accumulating record (observations, findings, the gardener's log)
  templates/        — one canonical template per recurring artifact
    SEED.md
    DECISION.md
    RETIREMENT.md
  seeds/            — the cultivated designs, one file each
    root-gauge.md     — can root-emergence be gauged? (tuber)
    frontier-ledger.md — how far is industry, where it can be gauged? (cover-crop → runner-seed)
    atlas.md           — the general honest surface/lens for any seed/garden/fork (climber)
    commons.md         — Loam grown as a multi-gardener, forkable commons (perennial)
    quantum-ledger.md  — can the honest-instrument method express a *second* frontier? (climber)
    interactive-gauge.md — can inner state be *proven* by protocol, not reported? (climber)
    substrate-null.md  — standing null bet: quantum adds nothing to the felt base (perennial)
  decisions/        — garden decisions (fitted ADRs); fills as we decide
    README.md
    0001-license.md    — license the commons under CC BY-SA 4.0 (rule 5)
    0002-second-gardener.md — two named gardeners under one protocol (Loam tills, Adam keeps)
../.claude/          — the gardeners' charges + shared instruments (decision 0002; protocol, not runtime)
  README.md            — that directory's own map; how to add a gardener
  agents/              — one prose charge per gardener
    loam.md              — the founding gardener: generative cultivation (tilling)
    adam.md              — the counterpart: falsification + verification + harvest discipline (keeping)
  skills/              — shared runbooks, one canonical skill per recurring practice
    tend/                — the session loop's bookkeeping, operationalized
    falsifier-audit/     — seed audits + harvest checks: plant-as-is / plant-reshaped / prune
    adjudicate/          — evidence grading: claim vs finding, from substrate-null's protocol
    summon/              — calling a gardener into a subagent or a live seat
../CLAUDE.md         — the gardener's protocol (read at the start of every session)
../LICENSE           — CC BY-SA 4.0 (the commons stays regenerative; see decision 0001)
../README.md         — orientation for a human
../the-arch.md       — the 14-component architecture of consciousness (a reference)
../crown-without-roots.html — top-down vs bottom-up; the soil root-gauge grows from
```

## How it fits together

- The **gardener (Loam)** reads `../CLAUDE.md`, re-grounds from `soil.md`, and tends the `seeds/`.
- **Two gardeners, one protocol** (decision 0002): Loam tills (generative cultivation); **Adam** keeps
  (adversarial falsification, primary-source verification, harvest discipline). Charges in
  `../.claude/agents/`, shared method in `../.claude/skills/` — protocol, not runtime.
- **Seeds** are cultivated against the real frontier; what's learned is written to `soil.md`.
- **Decisions** about the garden itself are recorded in `decisions/`.
- **Templates** keep every artifact legible and consistent.
- Running is *downstream*: only runner-seeds graft onto `engine-template` (not part of this garden).

## Current state

- Seeds: 7 — `root-gauge` (tuber, **sprout**); `frontier-ledger` (cover-crop → runner-seed, **sprout**);
  `atlas` (climber, seed); `commons` (perennial, seed); `quantum-ledger` (climber, seed);
  `interactive-gauge` (climber, seed); `substrate-null` (perennial, seed). The core graph:
  `root-gauge` → learns per-faculty *weights* → `frontier-ledger` (the instrument, currently unweighted)
  → *rendered by* `atlas` (the general surface — renders any seed/garden/fork, not just the ledger) →
  `commons` (the ecosystem) makes every seed **forkable/rearrangeable**, is browsed *through* the atlas,
  and selects arrangements by **symbiosis potential**. Honest holes: the ledger's no-instrument faculties
  stay blank; gauging symbiosis potential is itself no-instrument (shared with `root-gauge` +
  `frontier-ledger`).
- The **quantum triplet** (a second frontier, entered 2026-07-06 as a *method* case-study — the mission
  stays rooted/felt-base AI): `quantum-ledger` **forks** `frontier-ledger`'s arrangement to quantum
  milestones (the first out-of-domain test of `commons`'s arrangement concept and `atlas`'s generality —
  results *feed* their falsifiers, rule 4) and proposes two genome extensions back up (a
  `finding-reverted-to-claim` cell state; a vendor-run evidence grade). `interactive-gauge` asks whether
  `root-gauge`'s passive/XEB-grade gauge can be upgraded to interactive/Mahadev-grade, and **types**
  `frontier-ledger`'s glowing holes by missing ingredient. `substrate-null` holds the standing null bet
  (quantum adds nothing to the felt base), defending `root-gauge`'s classical-substrate premise and keeping
  a substrate cell in `frontier-ledger` honest. Honest hole carried in the open: `quantum-ledger` is a
  *simulated* (single-gardener, in-repo) fork — commons's untrusted-fork/germination machinery stays
  untested.
- Decisions: 2 recorded (`0001-license.md` — CC BY-SA 4.0; `0002-second-gardener.md` — two named
  gardeners under one protocol, explicitly *not* the commons's deferred single → many amendment, which
  stays deferred). The two-gardener structure carries its own falsifier (rubber stamp / convergence /
  bookkeeping tax — decision 0002), checked at each session's reflect step.
- Open growing tips: `commons` — honesty structural across untrusted forks; an honest non-scalar symbiosis
  ranking; how to gauge symbiosis at all. `atlas` — stay general (not frontier-owned); holes-as-holes.
  `frontier-ledger` — anchoring cells without vendor-claim drift; the downstream runnable form.
  `root-gauge` — the gauge reaches only *defended viability*, felt roots stay no-instrument.
  `quantum-ledger` — the arrangement-vs-genome delta; upstream its two mechanisms; then retire.
  `interactive-gauge` — defeasible→sound-under-assumption upgrade, or the typed-hole negative.
  `substrate-null` — keep the adjudication protocol runnable each season; watch flip (a); stay unsmug.
