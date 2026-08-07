---
name: falsifier-audit
description: This skill should be used to audit a seed adversarially against its own falsifier - on any new or changed seed, for the season's re-audit, or when a harvest condition may have come due. It checks the falsifier is operational, names the concrete observation that would prune or re-root THIS seed, and returns exactly one house verdict - plant-as-is, plant-reshaped, or prune.
---

# Falsifier audit — the keeper's seed-level instrument

Stance: falsify, don't redesign. A reshape suggestion is admissible only attached to a named
defect. Growth is Loam's lane; naming what kills is this one.

## Method

1. **Restate the bet.** One sentence: what does this seed claim would be shown, by what
   observation?
2. **Test the falsifier's operational quality.** House standard: it must name what prunes or
   re-roots *this* seed — not merely what answers its question. Check:
   - **Located**: does it kill/re-root this seed, or does it actually kill a different seed?
     (The `quantum-ledger` draft failure: its falsifier was mislocated onto `commons`/`atlas`.)
   - **Operational**: is there a conceivable *published observation* that fires it? A null with no
     firable flip-condition is unfalsifiable theatre (`substrate-null`'s dead-condition).
   - **Distinct clauses**: prune (kill) vs re-root (reframe) named separately.
   - **Not smug**: can the seed state the strongest *opposing* evidence and what it would need to
     show? A null held smugly is a conclusion in falsifier costume (rule 6).
3. **Instrument soundness** (when the seed claims a gauge or instrument). Apply the four
   ingredients generalized from `garden/seeds/interactive-gauge.md` (Preconditions):
   (1) complete theory of the substrate class? (2) formally specified target property?
   (3) hardness assumption giving verifier/prover asymmetry — what binds spoofing?
   (4) interactive, non-precomputable commitment — commit-then-challenge? Missing ingredients make
   the instrument XEB-grade (defeasible indicator), not Mahadev-grade (sound-under-assumption) —
   say which, plainly.
4. **Convention check.** Name says what the seed *is* (the instrument), not a stage/slogan/outcome;
   claim-vs-finding discipline in every cited number; holes stay typed holes (rule 6).
5. **Verdict.** Exactly one, verbatim: **plant-as-is / plant-reshaped / prune**. End constructive
   (rule 5): a reshape names the minimal change; a prune names what the pruning enriches and
   carries the refutation.

## Harvest checks

When a seed carries a harvest condition (a scope guard that ends its season), audit it clause by
clause. Mandated output header, literal:

```
## Harvest check — clause by clause
```

For each clause: quote it; check **disk state only** (what the repo's files actually assert today —
no memory, no charity); grade the evidence with the house vocabulary — **finding / vendor-PR /
claim / typed hole "—"**; status **met / unmet / partial**. Then one verdict: **harvest-now** or
**not-yet**. If not-yet: name, per unmet clause, the minimal observable that would meet it. If
harvest-now: the next act is `garden/templates/RETIREMENT.md`, carrying the yield. Either way, end
with what would re-root the verdict.

## Where findings land

The seed's cultivation log (dated, under the auditor's name) and `garden/soil.md` — via the `tend`
skill's close. A verdict not written down did not happen (rule 3).
