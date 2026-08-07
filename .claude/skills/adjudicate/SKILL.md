---
name: adjudicate
description: This skill should be used to grade a piece of outside evidence before the garden anchors to it - any frontier-watch entry, any cited number, any vendor announcement. It locates and reads the primary source, applies the independence and survival-window tests generalized from substrate-null's adjudication protocol, downgrades vendor-run results, and assigns exactly one house grade.
---

# Adjudicate — evidence grading before anchoring

Prime directive (soil, 2026-06-27, rule 6 sharpened): **a web-search summary is a claim *about* a
finding, not a finding — anchor to the primary source or mark it claim.**

## Method

1. **Locate the primary.** arXiv id, DOI, or the published artifact itself. Read what the primary
   actually claims, in its own conditions — not the press framing, not an aggregator's summary. No
   primary located → the grade is **claim**, full stop.
2. **Independence test** (generalized from `garden/seeds/substrate-null.md`, the adjudication
   protocol): independent group? Independent apparatus/data? Same conditions as the claim being
   graded, or a narrower lab regime being stretched? Replication by the claimant's own team is not
   independence.
3. **Survival window.** Is the result dated and revisitable? What would supersede it, and has
   anything? (The dequantization idiom: a speedup that a classical baseline later matches was a
   finding *of its season*, not a standing one.) Note the window with the grade.
4. **Vendor downgrade.** Vendor-run results cap at **vendor-PR** (vendor-run, peer-reviewed, not
   independently replicated) even when peer-reviewed. Roadmaps, launch blogs, and
   pre-peer-review announcements are **claim**. A previously graded finding that fails
   re-adjudication demotes to **finding-reverted-to-claim** — record the demotion, never silently
   re-grade.
5. **Assign exactly one grade**, verbatim: **finding / vendor-PR / claim / typed hole "—"**.
   No instrument, no measurement, no primary that could exist → the cell is a typed hole: state
   *what's missing*, never a guess, never a zero.

## Discipline

- The grade travels with the citation, everywhere the number appears.
- Grading is done by someone who does *not* need the claim to be true. If you want it true, hand
  it to the keeper (`.claude/agents/adam.md`).
- Findings land per `tend`: dated, in the soil's frontier watch, grade in bold.
