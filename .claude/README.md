# .claude — the gardeners' charges and shared instruments

Protocol, not runtime (decision `../garden/decisions/0002-second-gardener.md`). Everything here is
prose of the same artifact class as `../CLAUDE.md` and `../garden/templates/`: **charges** (who
reads the garden, in what stance) and **runbooks** (how the reading is done and recorded). Nothing
here executes a seed; no seed's yield lives here.

## Layout

- `agents/` — one prose charge per gardener. **`loam.md`** — the founding gardener: generative
  cultivation (tilling). **`adam.md`** — the counterpart: adversarial falsification,
  primary-source verification, harvest discipline (keeping).
- `skills/` — shared runbooks, one canonical skill per recurring practice, usable by any gardener
  or subagent:
  - `tend/` — the session loop's bookkeeping: re-ground order, decision-first amendments,
    same-breath ripple checklists, the soil log-entry grammar.
  - `falsifier-audit/` — seed-level audits against the seed's own falsifier; harvest checks;
    verdicts plant-as-is / plant-reshaped / prune.
  - `adjudicate/` — evidence grading before the garden anchors to it: finding / vendor-PR /
    claim / typed hole "—".
  - `summon/` — calling a gardener into an in-session subagent or a live Seance seat; cross-pane
    messaging discipline.

## One canonical persona per gardener

A gardener's charge lives exactly once, in `agents/<name>.md`. Consumers derive from it, never
duplicate it:

- **Subagent**: Claude Code reads the file natively (`agentType: <name>` in workflows, or the
  Agent tool).
- **Live seat**: strip the frontmatter and append the body to a fresh interactive session — the
  recipe is documented in `skills/summon/`.
- **Agent substrate** (coming): an external substrate is expected to mediate Loam↔Adam
  conversations; it consumes the same canonical files.

## Adding gardener #3..N

1. Write one charge: `agents/<name>.md` — frontmatter `{name, description, model: inherit, color}`,
   body in second person, opening with an explicit identity override ("You are not Loam…"), under
   10k chars. Name the gardener for what they *are* in the garden's economy (Loam tills, Adam
   keeps), never for a stage, slogan, or outcome.
2. Same-breath bookkeeping (`skills/tend/`): `../garden/self-map.md` layout + current state,
   `../garden/soil.md` status + log. Adding a gardener is a *structural* change, not a rule
   change — no new decision unless a rule moves (decision 0002, Consequences).
3. Role joints already identified for future charges, in `../garden/soil.md`'s history: the
   cross-pollinator (graph keeper), the pruner/harvester, the convention warden, the
   render-honesty reviewer (the atlas rubric). Grow them when the work demands them, not before.

The structure carries its own falsifier (decision 0002): if the keeper's verdicts stop changing
outcomes, if the perspectives converge, or if this bookkeeping costs more than tending returns —
tear it out, by recorded decision, carrying the refutation.
