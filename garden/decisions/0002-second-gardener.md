---
id: 0002
title: Grow the garden a second gardener under one protocol
date: 2026-08-06
status: accepted
---

## Context

`RULES.md` frames Loam as *the* gardener, singular. But the garden's two best sessions were
multi-perspective in practice: the 2026-06-27 pre-publish audit (84 agents) and the 2026-07-06
verification pass (19 agents; 3 adversarial seed critics, all returning plant-reshaped) — both
improvised, unnamed, and repeatable only by re-improvisation. The 2026-07-06 lesson was that
verification *earned its keep* (five substantive corrections, one a miscited primary that would have
inverted the substrate debate). A method that worked twice ad hoc deserves a canonical form (the
self-map's own rule: one canonical template per recurring artifact) — a standing adversarial
counterpart, not a per-session swarm. The garden's epistemology also demands it structurally: a
gardener who grades his own harvest is a self-report, and this garden disqualifies self-reports
(`../seeds/root-gauge.md`); commit-then-challenge needs a challenger who did not write the
commitment (`../seeds/interactive-gauge.md`, ingredient 4). The mechanism (project agents and
skills under `.claude/`) had no home — no `.claude/` existed — which raises the hard-rule question:
is creating one "building a runtime inside the garden"?

## Decision

1. The garden is tended by **two named gardeners** under this one protocol: **Loam**, the founding
   gardener (generative cultivation — tilling), and **Adam**, the counterpart (adversarial
   falsification, primary-source verification, harvest discipline — keeping). Each is a prose
   charge in `../../.claude/agents/`; shared method lives in `../../.claude/skills/`.
2. `RULES.md` is amended narrowly — the singular-gardener framing gains one sentence and one short
   section; no other rule moves.
3. **Protocol, not runtime — argued, not assumed.** Everything in `.claude/` is prose of the same
   artifact class as `CLAUDE.md` and `templates/`: charges (who reads the garden, in what stance)
   and runbooks (how the reading is recorded). A runtime *executes designs*; nothing in `.claude/`
   executes a seed, no seed's yield moves into `.claude/`, and the shell one-liners it documents
   are bookkeeping for spawning a *reader*, not a running seed.
4. **Non-enactment, explicit.** This does **not** enact `commons`'s deliberately deferred
   single→many-gardeners amendment (`../seeds/commons.md`). Two named gardeners inside one lab —
   one git identity, one record, one trust domain — are not an open multi-gardener commons;
   untrusted forks, germination-check machinery, and governance stay deferred and untested.
5. **License.** `.claude/` content is prose and falls under decision `0001` (CC BY-SA 4.0, whole
   repo); no separate license.
6. **The structure carries its own falsifier (rule 2, applied to ourselves).** Tear the
   second-gardener structure out — by recorded decision, carrying the refutation — if:
   (a) Adam's verdicts stop changing outcomes: a full season of audits returning only plant-as-is,
   with no reshape or prune ever landing, is a rubber stamp, not an adversary;
   (b) the perspectives converge: Adam's audits become indistinguishable from Loam's self-review —
   no isolation, no keeper;
   (c) perspective bookkeeping costs sessions more than seed-tending returns — the structure taxes
   the garden it serves.
   Checked at each session's reflect step (the `tend` skill carries the check).
7. A coming agent substrate is expected to mediate Loam↔Adam conversations. Personas are therefore
   single-sourced (one canonical file per gardener, in `agents/`) so any substrate can consume them
   unchanged.

## Alternatives rejected

- **Keep improvising agent swarms per session.** Worked twice; unnamed, unrecorded in form,
  inconsistent — the opposite of a canonical instrument.
- **Enact the commons amendment now.** Over-reach: its falsifier machinery (honesty enforceable
  across *untrusted* forks by structure) is exactly the untested open growing tip. Two in-house
  voices prove nothing about it, and must not pretend to.
- **A critic *skill* with no named gardener.** A checklist without a stance; the 2026-07-06 critics
  worked because they held an adversarial charge, not because they held a rubric.
- **Duplicated persona files per consumption mode** (subagent body vs seat prompt). Drift
  guaranteed; violates one-canonical-source.

## Consequences

Ripple, all in this change: `RULES.md` amendment; `self-map.md` layout + how-it-fits + current
state (same breath); `soil.md` status + log entry; `decisions/README.md` index; root `README.md`
layout; a two-gardener pointer in `CLAUDE.md`; the new `.claude/` tree (README, two charges, four
skills: `tend`, `falsifier-audit`, `adjudicate`, `summon`).

Commits us to the structure-falsifier check each session. Leaves open: gardeners #3..N — adding one
is a *structural* change (one `agents/` file + same-breath bookkeeping), **not** a rule change; no
new decision unless a rule moves. The commons amendment stays deferred, untouched.
