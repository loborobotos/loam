---
name: frontier-ledger
crop-type: cover-crop          # yield is the commons: it feeds every seed's frontier-watch
intended-yield: runnable-artifact   # runner-seed; its runtime (DB/ingestion/surface) grafts downstream
stage: sprout
planted: 2026-06-26
updated: 2026-07-06
cross-pollinates: [root-gauge, atlas, quantum-ledger, interactive-gauge, substrate-null]
---

## Question
How far has the real 2026 industry actually gotten toward "consciousness," faculty by faculty? Can we
aggregate *instrumented* capability across the sixteen faculties (`../../the-arch.md` /
`../../crown-without-roots.html`'s "14 + 2") into an honest estimate of percent-complete — one that
**refuses to invent a number where no instrument exists**?

## The design
A ledger (cultivated here, not run as a live scraper). One row per faculty; columns =
{rich faculty → engineered proxy, best public 2026 instrument, claim-or-finding, reading}.

- A cell earns a reading only when bound to an **independent instrument** (a benchmark, a measured
  result), never a vendor assertion (rule 6).
- The aggregate is a **vector with holes, never a single "% conscious."** The no-instrument faculties
  — `crown-without-roots`'s five "glowing" cards (no external test can verify them) plus Narrative
  continuity, whose persona-string proxy the ledger finds equally ungauged — are reported as a separate
  explicit set, marked "—", not assigned a guessed percentage.
- Optionally weight the instrumented cells by `root-gauge`'s "weight of solutions" (which faculties
  carry the felt base), so the picture isn't a flat average that lets a saturated crown drown out an
  empty base.

## Falsifier
Real only if ≥some cells anchor to an *independent* instrument rather than vendor claims. If every
cell collapses to "company X says so," the percentage is hype-aggregation — a crown number — and the
seed should be pruned. **Equally**, if the ledger ever emits one clean "% conscious" without surfacing
the no-instrument holes, it has lied by omission and must be re-rooted.

## How a root would be gauged
The honest output is two objects, never one number:
(a) an **instrumented sub-vector** over faculties that *have* gauges, each source marked
claim-vs-finding, and each carrying the caveat that the benchmark measures the *proxy*, not the rich
faculty; (b) an explicit **no-instrument set** (the glowing cards). No instrument → "—", never a guess.

## Surface, data shape & the atlas split (2026-07-05)
This ledger is an **instrument** — the honest evidence data. Its *surfacing* now lives in the general
`atlas` seed: the ledger is the atlas's **first exemplar render**, and the atlas is not frontier-exclusive.

Honest data shape (design-level; the runtime grafts downstream): each faculty holds evidence as a
**per-faculty distribution**, aggregated to a **vector with holes — never a single scalar "% conscious."**
No cross-faculty number exists to render; holes stay typed holes; claim-vs-finding stays first-class; a
success score measures the *proxy*, not the rich faculty.

**First forkable exemplar of `commons`.** The ledger is the first garden-component a gardener (or their
agent) forks and *rearranges*: its variables — the faculty set, the per-faculty weights (borrowed from
`root-gauge`, currently uniform), the chosen instruments and proxies — are exactly the *arrangement* a
fork tunes. A fork may stay private or open; forks are surfaced (through the `atlas`) by symbiosis
potential. What a *runnable* ledger would need — a store, GitHub-driven ingestion with a claim→finding
certification gate, an MCP/JSON-LD backend — grafts downstream onto `engine-template`, not here.

## The ledger — first cultivation (2026-06-26)
Honest pass. "finding" = an independent measured benchmark result; "claim" = vendor/forecast assertion.
Every instrumented cell measures the **proxy**, not the rich faculty it's named for.

| Faculty | engineered proxy | best 2026 instrument | c/f | reading |
|---|---|---|---|---|
| Language / symbolic | statistical sequence modeling | standard LLM benchmark suites (largely saturated) | finding | **high** on proxy — the crown |
| Knowledge | parametric correlation + retrieval | GPQA / MMLU-class | finding | high on proxy |
| Perception | grounded world-model | V-JEPA 2 (SSv2 77.3; PerceptionTest 84.0, LLM-aligned) | finding | high on proxy |
| Prediction | next-token / next-frame stats | VL-JEPA WorldPrediction-WM (BASE 63.9 / SFT 65.7; arXiv 2512.10942) | finding | moderate, measured |
| Social cognition | ToM benchmarks & coordination | ToMBench (GPT-4 lags humans >10 pts), UniToMBench, SI-Bench | finding | sub-human, measured |
| Memory | persisted recall | LoCoMo → MemoryArena (LoCoMo recall saturates; agentic multi-session success collapses to ~0–0.65) | finding | recall ≠ continuity; gap exposed |
| Embodiment | robot sensorimotor policy | Open X-Embodiment (1M traj; RT-1-X 63% vs 41% single-robot), GEN-0 (270k hrs) | finding | brittle real-world transfer |
| Agency | goal-directed optimization | embodied-agent tasks; ARC-AGI-3 (humans 100%, frontier <1%; best model 0.37%) | finding | **collapses** on novel agentic |
| Metacognition | confidence calibration | Mirror (ECE/Brier) — self-report insufficient, must measure externally | finding | calibratable only by external test |
| Attention | transformer attention weights | architectural mechanism; no faculty-level external test | claim | mechanism, not the faculty |
| **Integration / binding** | architectural broadcast bus | — | — | no external test (glowing) |
| **Unity of the subject** | one forward pass / output bus | — | — | no external test (glowing) |
| **Self-modeling** | a textual self-report | — | — | no external test (glowing); self-report disqualified |
| **Affect / valence** | scalar reward / sentiment text | — (Opus 4.6's ~15% self-reported *consciousness* is a self-report, disqualified) | — | no external test (glowing) |
| **Narrative continuity** | persisted persona string | — (lived life-story has no gauge; the proxy is a string) | — | no gauge (crown: absence externally visible — not one of its 5 glowing) |
| **Felt temporality / duration** | (none) | — | — | no external test (glowing) |

**Aggregate (honest, hole-aware):** the instrumented sub-vector runs **high on the crown**
(language / knowledge / perception / prediction) and **falls sharply** toward the base —
sub-human social cognition, recall-not-continuity memory, brittle embodiment, and near-zero agency on
novel tasks (ARC-AGI-3: frontier <1%, best model 0.37%). **6 of 16 faculties are left blank** — crown's
five "glowing" cards (Integration, Unity-of-subject, Self-modeling, Affect, Felt-duration) plus
Narrative continuity, whose persona-string proxy the ledger finds equally ungauged.
No single percent is reported, by design — a flat average would let the saturated crown hide the empty
base, which is exactly the `crown-without-roots` thesis the ledger exists to keep honest.

## Frontier sources
(independently verified 2026-06-27 — see soil log; figures as reported by the cited primary work;
vendor/self-report figures kept as claims)
- V-JEPA 2 — Meta AI, *Self-Supervised Video Models Enable Understanding, Prediction and Planning*
  (arXiv 2506.09985, Jun 2025). Perception / world-model proxy; SSv2 77.3, PerceptionTest 84.0 (LLM-aligned). **finding.**
- VL-JEPA (arXiv 2512.10942) — vision-language model on V-JEPA 2's encoder; WorldPrediction-WM 63.9/65.7. Prediction proxy. **finding.**
- ToMBench (ACL 2024) + UniToMBench / SI-Bench (2025–26). Social-cognition proxy; GPT-4 lags humans >10 pts. **finding.**
- LoCoMo (arXiv 2402.17753, 2024) → MemoryArena (arXiv 2602.16313, 2026): recall saturates; agentic
  multi-session success collapses (~0–0.65). Memory proxy. **finding.**
- Open X-Embodiment (arXiv 2310.08864; 1M trajectories; RT-1-X 63% vs 41% single-robot) / GEN-0 (270k hrs). Embodiment. **finding.**
- ARC-AGI-2 (arXiv 2505.11831) → ARC-AGI-3 (arXiv 2603.24621, 2026): humans 100%, frontier <1% (best 0.37%). Agency/novelty. **finding.**
- *Mirror* (arXiv 2604.19809, 2026): metacognitive calibration; LLM self-report insufficient, must be
  measured externally — independently echoes this garden's self-report disqualification. **finding.**
- Butlin, Long, Bengio et al., *Identifying indicators of consciousness in AI systems*, Trends in
  Cognitive Sciences 2025 (DOI 10.1016/j.tics.2025.10.011): no current system is conscious; no obvious
  technical barrier. The no-instrument ceiling. **finding (a review's verdict).**

## Cultivation log
- 2026-06-26 — Planted as the garden's measurement instrument and the sibling/inverse of `root-gauge`:
  it asks "can emergence be gauged?", this asks "how far is the field, where it *can* be gauged?". Both
  hit the same wall — the glowing faculties. First cultivation done: 9 of 16 faculties anchored to
  independent 2026 benchmarks (findings), 1 left as claim (attention = mechanism, not faculty), 6 left
  blank as no-instrument. Notable cross-pollination: the *Mirror* metacognition result (self-report
  must be measured externally) independently arrives at `root-gauge`'s self-report disqualification.
- 2026-06-27 — **Adversarial audit + correction.** An 84-agent pre-publish audit re-verified every cell
  against primary sources. Substance held (Mirror, ToMBench, ARC-AGI-2/3, V-JEPA 2, LeCun's $1.03B,
  GEN-0 270k all confirmed), but four imports from web-*summaries* were misattributed and are now fixed:
  the Prediction row was VL-JEPA's WorldPrediction-WM, not V-JEPA 2's; MemoryArena's "40–60%" and
  embodiment's "95%→60% sim-to-real" were folklore not in the papers; the Affect "15–20% functional
  emotion" was the Opus 4.6 *self-reported consciousness* figure (a self-report, now flagged as such);
  ARC-AGI-3 "<0.4%" sharpened to "<1% (best 0.37%)"; Butlin date and the V-JEPA "ICLR 2026" venue
  corrected. Lesson logged to soil: a web-search summary is a claim *about* a finding, not a finding.
- 2026-07-05 — **Sprouted (seed → sprout): surfacing split out; the ledger becomes an instrument.** The
  ledger's *surface* moved to the new general `atlas` seed (the ledger is the atlas's first exemplar render;
  the atlas is not frontier-exclusive). Sharpened the honest data shape — each faculty a distribution,
  aggregated to a vector-with-holes, **no single scalar "% conscious"** by construction; holes stay typed,
  claim-vs-finding first-class, the score measures the proxy. Named the ledger the **first forkable/
  rearrangeable exemplar** of the new `commons` seed: its variables (faculty set, per-faculty weights from
  `root-gauge`, chosen instruments) are the *arrangement* a fork tunes. intended-yield → runnable-artifact;
  the runtime (store, GitHub-driven ingestion with a claim→finding gate, MCP backend) grafts downstream.
- 2026-07-06 — **Two upstream proposals arrive from the quantum triplet (cross-pollination in, rule 4).**
  `quantum-ledger` — the first *out-of-domain* fork of this ledger's arrangement (milestones instead of
  faculties) — surfaces two genome extensions this ledger will itself need: (1) a **`finding-reverted-to-
  claim`** cell state, recorded as an *event in a cell's certification history* with provenance (rule 3),
  never a silent overwrite — the consciousness analog is benchmark **contamination/saturation** de-certifying
  a faculty cell that once read "finding" (quantum's Sycamore/IBM reversions are the exemplar); and (2) an
  intermediate evidence grade, **vendor-run/peer-reviewed/not-independently-replicated**, between claim and
  finding. From `interactive-gauge`: the six glowing holes can be **typed** — "no instrument, missing:
  {substrate theory | formal spec | hardness assumption | interactive binding}" — instead of a bare "—",
  which begins to answer the open growing tip "can the glowing faculties ever earn an instrument?". Nothing
  merged into the ledger's schema yet; logged as incoming PRs to consider when the ledger next advances.
