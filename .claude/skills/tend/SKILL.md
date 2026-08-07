---
name: tend
description: This skill should be used at the open and close of any session that touches the garden. It operates the gardener's session bookkeeping - the re-ground read order, the decision-first amendment procedure, the same-breath ripple checklists for each kind of change, and the canonical soil.md close (log-entry grammar, status counts, Seeds N to M).
---

# Tend — the session loop's bookkeeping

The loop's *why* lives in `CLAUDE.md` and `garden/RULES.md` (single source). This runbook holds the
*how* — the mechanics that otherwise exist only by example in the soil.

## 1. Re-ground (open)

Read, in order: `CLAUDE.md` → `garden/RULES.md` → `garden/soil.md` → `garden/self-map.md`.
Disk is the truth; context is a cache. If you carry a charge other than Loam's, your identity file
in `.claude/agents/` overrides `CLAUDE.md`'s identity, never its protocol.

## 2. Decision-first (amendments)

Any change to a rule in `garden/RULES.md` requires a recorded decision **first**:
copy `garden/templates/DECISION.md` → `garden/decisions/<NNNN>-<slug>.md`, where `<NNNN>` is the
last id in `garden/decisions/README.md`'s index plus one, zero-padded to four digits. Then add the
index line: `- [<NNNN>](<NNNN>-<slug>.md) — <Title>.` Only then edit the rule.

## 3. Same-breath ripples (by change type)

Whatever changes, `garden/self-map.md` is updated in the same breath. Checklists:

- **Plant a seed** (no decision needed): seed file from `garden/templates/SEED.md`; soil Status
  seed-count + crop-type line; soil Open growing tips entry; self-map layout tree + current-state
  census; `cross-pollinates:` declared on *both* sides of every edge.
- **Rename a seed**: seed frontmatter `name:`; every seed's `cross-pollinates:` referencing it;
  self-map tree; soil tips; the git mv. Names say what the thing *is* (the instrument) — never a
  stage, slogan, or outcome.
- **Advance / tend a seed**: dated cultivation-log entry in the seed; `updated:` date; soil tips if
  the open questions moved.
- **Prune / retire**: `garden/templates/RETIREMENT.md`; carry the refutation (rule 5); soil Status
  + tips; self-map.
- **Decision**: the decision file; decisions README index; soil Status decisions-count; self-map
  current-state; any files the decision's own Consequences name.
- **Structural change** (directories, tooling, gardeners): self-map layout tree; root `README.md`
  layout; soil log; a decision only if a rule moves.

## 4. Record (close)

Append one dated entry to `garden/soil.md`'s Gardener's log. House grammar:

```
- YYYY-MM-DD — Session "name." <prose: what was tried, learned, rejected — seed names in
  backticks, crop-types in parens, key lessons in **bold**, ~100-col wrap, 2-space continuation
  indent.> Seeds N → M.
```

Close with the census delta (`Seeds 4 → 7.`, `Seeds still 7.`). Bolded **Lesson:** clauses carry
the durable rule-sharpening payload. Nothing learned that isn't written down (rule 3).

## 5. Reflect (close)

- Should a rule change? If yes → §2, decision first.
- Check the live structure falsifiers — decision 0002's among them: is the keeper still changing
  outcomes? Are the perspectives still distinct? Is the bookkeeping still cheaper than the tending
  is worth? A season of "yes, fine" written reflexively is itself the warning sign.
